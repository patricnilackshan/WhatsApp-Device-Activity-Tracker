# How It Works

A technical walkthrough of the Device Activity Tracker: how it probes a device,
how it measures activity, how it counts devices, and how WhatsApp authentication
and transport actually work underneath.

> ⚠️ **Educational / research use only.** This documents a known privacy weakness
> in silent delivery receipts (see the "Careless Whisper" paper referenced in the
> main README). Only track devices you own or have explicit consent to track.

---

## Table of contents

1. [The core idea](#1-the-core-idea)
2. [Adding a target: verify, profile picture, name](#2-adding-a-target-verify-profile-picture-name)
3. [The probe: delete vs reaction](#3-the-probe-delete-vs-reaction)
4. [Measuring RTT from the ACK](#4-measuring-rtt-from-the-ack)
5. [Online vs Standby: the threshold](#5-online-vs-standby-the-threshold)
6. [Per-device bucketing (JID vs LID)](#6-per-device-bucketing-jid-vs-lid)
7. [Counting devices (authoritative USync query)](#7-counting-devices-authoritative-usync-query)
8. [Device type labelling and limits](#8-device-type-labelling-and-limits)
9. [The transport: one encrypted WebSocket](#9-the-transport-one-encrypted-websocket)
10. [Noise vs Signal: two layers of encryption](#10-noise-vs-signal-two-layers-of-encryption)
11. [Authentication flow and the link-device QR](#11-authentication-flow-and-the-link-device-qr)
12. [Glossary](#12-glossary)

---

## 1. The core idea

When you send a message on WhatsApp, the recipient's device automatically returns
a **delivery receipt (ACK)** — without the user seeing anything. By measuring the
**Round-Trip Time (RTT)** between sending a probe and receiving that receipt, the
device's power state leaks:

- **Low RTT** → the radio/CPU is already awake (device in active use).
- **Higher RTT** → the device is in standby/doze; the push must wake the radio first,
  adding a large, fairly consistent delay.
- **No receipt** → device offline/unreachable.

The power-state delay is a **large, structured** contribution (often hundreds of ms
to >1s), while network jitter is **small and random** — which is why statistics can
separate the two despite RTT being noisy.

One-line model:

> Send a silent "operate on a message that doesn't exist" command every ~2 s →
> time the automatic ACK = **RTT** → compare to a dynamic **threshold** →
> classify **Online / Standby / Offline**.

---

## 2. Adding a target: verify, profile picture, name

When a number is submitted from the UI, the backend verifies it, starts a tracker,
and fetches display metadata (`src/server.ts`):

```ts
const targetJid = cleanNumber + '@s.whatsapp.net';
const results = await sock.onWhatsApp(targetJid);   // does this account exist?
const result = results?.[0];

if (result?.exists) {
    const tracker = new WhatsAppTracker(sock, result.jid);
    tracker.setProbeMethod(globalProbeMethod);
    tracker.onUpdate = (updateData) =>
        io.emit('tracker-update', { jid: result.jid, ...updateData });
    tracker.startTracking();

    const ppUrl = await tracker.getProfilePicture();           // profile icon
    let contactName = cleanNumber;
    const contactInfo = await sock.onWhatsApp(result.jid);
    if (contactInfo?.[0]?.notify) contactName = contactInfo[0].notify;

    io.emit('profile-pic',  { jid: result.jid, url: ppUrl });
    io.emit('contact-name', { jid: result.jid, name: contactName });
}
```

The profile icon is a single Baileys call (`src/tracker.ts`):

```ts
public async getProfilePicture() {
    try {
        return await this.sock.profilePictureUrl(this.targetJid, 'image');
    } catch (err) {
        return null;   // throws if no/hidden photo → UI shows "No Image"
    }
}
```

So **"No Image"** simply means that account has no public profile photo (or it is
privacy-restricted) and the call threw.

---

## 3. The probe: delete vs reaction

Every ~2 seconds a probe is sent to the **account JID** (WhatsApp fans it out to all
devices). Both methods target a **fake message ID** so nothing is ever displayed to
the user.

**Delete probe** (default) — `sendDeleteProbe`:

```ts
const randomMsgId = randomPrefix + randomSuffix;   // an ID that doesn't exist
const randomDeleteMessage = {
    delete: { remoteJid: this.targetJid, fromMe: true, id: randomMsgId }
};
const startTime = Date.now();                       // start the clock
const result = await this.sock.sendMessage(this.targetJid, randomDeleteMessage);

if (result?.key?.id) {
    this.probeStartTimes.set(result.key.id, startTime);
    const timeoutId = setTimeout(() => {            // no reply in 10 s → OFFLINE
        if (this.probeStartTimes.has(result.key.id!)) {
            this.markDeviceOffline(result.key.remoteJid, Date.now() - startTime);
        }
    }, 10000);
    this.probeTimeouts.set(result.key.id, timeoutId);
}
```

**Reaction probe** — `sendReactionProbe` — same idea, reacting to a non-existent message:

```ts
const reactionMessage = {
    react: { text: randomReaction, key: { remoteJid: this.targetJid, fromMe: false, id: randomMsgId } }
};
```

The recipient's app receives "delete/react message X", finds no message X, shows
nothing, but still ACKs the packet. That ACK is the signal.

The driving loop (`probeLoop`):

```ts
while (this.isTracking) {
    await this.sendProbe();                       // delete or reaction
    this.refreshDeviceList().catch(() => {});     // device count (throttled, §7)
    const delay = Math.floor(Math.random() * 100) + 2000;   // ~2 s, jittered
    await new Promise(r => setTimeout(r, delay));
}
```

---

## 4. Measuring RTT from the ACK

Two listeners catch replies. Normal receipts arrive via `messages.update`; "inactive"
receipts (from standby devices) bypass Baileys and are read straight off the socket:

```ts
this.sock.ev.on('messages.update', (updates) => { /* status === 3 → processAck */ });
this.sock.ws.on('CB:receipt', (node) => this.handleRawReceipt(node)); // type="inactive"
```

Status `3` = **CLIENT ACK** (device actually received it). `processAck` computes the trip:

```ts
private processAck(msgId, fromJid, type) {
    const startTime = this.probeStartTimes.get(msgId);
    if (startTime) {
        const rtt = Date.now() - startTime;              // elapsed = RTT
        clearTimeout(this.probeTimeouts.get(msgId));     // replied → cancel OFFLINE timer
        this.probeStartTimes.delete(msgId);
        this.addMeasurementForDevice(fromJid, rtt);
    }
}
```

---

## 5. Online vs Standby: the threshold

`determineDeviceState` compares a device's recent average RTT against a **dynamic
threshold** derived from the running median:

```ts
const movingAvg = metrics.recentRtts.reduce((a,b)=>a+b,0) / metrics.recentRtts.length; // last 3
const sorted = [...this.globalRttHistory].sort((a,b)=>a-b);
median = /* middle of sorted history */;
threshold = median * 0.9;                       // 90% of median

if (movingAvg < threshold) metrics.state = 'Online';    // fast → awake
else                       metrics.state = 'Standby';   // slow → dozing
```

Using the **median** (not the mean) and a **rolling** history makes the classifier
robust: one-off network spikes don't move the baseline, and if the network changes
(Wi-Fi ↔ mobile) the whole baseline shifts together so the awake/asleep *gap* survives.

Until enough samples exist the state is `Calibrating...`.

---

## 6. Per-device bucketing (JID vs LID)

The same physical device can be addressed two ways:

- **Phone-number JID**: `94771234567:0@s.whatsapp.net`
- **LID** (privacy alias): `198765432109876:0@lid`

Both are the same device. Each ACK's `fromJid` is reduced to a **device key** so these
collapse into one entry, while genuinely different devices stay separate:

```ts
private deviceKey(jid: string): string {
    const user = jid.split('@')[0];                       // "9477...:0" | "<lid>:0" | "9477..."
    const deviceId = user.includes(':') ? user.split(':')[1] : '0'; // suffix; 0 = primary phone
    return `dev:${deviceId}`;                             // dev:0, dev:1, ...
}
```

`deviceMetrics` (RTT history, state) is keyed by `dev:N`, so the phone-JID `:0` and
LID `:0` of one device pool together, while a real companion (`:1`) is its own bucket.

---

## 7. Counting devices (authoritative USync query)

The device **count is not inferred from who replies** (a closed laptop never ACKs, and
phone+LID would double-count). Instead it is queried directly from WhatsApp's servers
via `getUSyncDevices`, which returns every registered device — online or not:

```ts
private async refreshDeviceList(force = false) {
    const now = Date.now();
    if (!force && now - this.lastDeviceListFetch < 20000) return;   // throttle to 20 s
    this.lastDeviceListFetch = now;

    // useCache=false → fresh; ignoreZeroDevices=false → include the primary phone
    const results = await this.sock.getUSyncDevices([this.targetJid], false, false);

    const byIndex = new Map<number, string>();   // dedupe by device index (phone-JID + LID)
    for (const r of results) {
        if (typeof r.device === 'number' && !byIndex.has(r.device)) byIndex.set(r.device, r.jid);
    }
    this.knownDevices = Array.from(byIndex.entries())
        .sort((a,b) => a[0]-b[0])
        .map(([device, jid]) => ({ device, jid }));
}
```

Under the hood this sends a USync `iq` (see §9) and parses a `<device-list>` of
`<device id="N"/>` entries. `this.knownDevices.length` is the authoritative count.

`sendUpdate` builds the UI payload from that list and attaches RTT state per device:

```ts
const kindOf = (index) => index === 0 ? 'Phone' : 'Linked device';

devices = this.knownDevices.map(({ device, jid }) => {
    const metrics = this.deviceMetrics.get(`dev:${device}`);
    return {
        jid: metrics?.jid ?? jid,
        index: device,
        kind: kindOf(device),
        state: metrics?.state ?? 'Calibrating...',  // not replied yet → Calibrating
        rtt:  metrics?.lastRtt ?? 0,
        avg:  /* mean of recent RTTs */
    };
});

const data = {
    devices,
    deviceCount: this.knownDevices.length || this.deviceMetrics.size,
    presence: this.lastPresence,
    median: globalMedian,
    threshold: globalThreshold
};
```

This is why a target on **phone + laptop** correctly shows **2 devices**, with the
laptop listed as `Calibrating...` until it answers a probe.

---

## 8. Device type labelling and limits

WhatsApp's device-list protocol (`USyncDeviceProtocol`) returns only:

- `id` — the device index,
- `keyIndex` — an encryption key counter,
- `isHosted` — whether it is a cloud/business-hosted device.

It does **not** return the OS or app. WhatsApp deliberately does not expose a contact's
device types (no "iPhone" / "MacBook" / "Chrome"). The reliable, honest labelling is:

- **index 0 → Phone** (always the primary device),
- **index ≥ 1 → Linked device** (WhatsApp Web / Desktop / companion phone).

Anything more specific for a remote account would be a guess, not fact.

---

## 9. The transport: one encrypted WebSocket

WhatsApp has **no REST API**. Everything runs over a single WebSocket:

```
wss://web.whatsapp.com/ws/chat        (origin: https://web.whatsapp.com)
```

Data is sent as **stanzas** — structured binary nodes (XMPP-style: tag + attributes +
children). The main kinds:

| Stanza | Purpose |
|--------|---------|
| `iq` (info/query) | request/response RPC; its `xmlns` names the operation |
| `message` | content being sent — **the delete/reaction probes** |
| `receipt` | delivery/read ACK — **the reply timed for RTT** |
| `presence` | online/typing status |
| `notification` | server-pushed events |

Because each `iq` is addressed by `xmlns`, those namespaces *are* WhatsApp's functional
"endpoints". Examples used by Baileys:

| `xmlns` | Operation |
|---------|-----------|
| `usync` | device list / contact existence (`getUSyncDevices`, `onWhatsApp`) |
| `encrypt` | upload/fetch Signal pre-keys |
| `md` | multi-device management |
| `w:profile:picture` | profile photo URL |
| `privacy`, `blocklist` | privacy settings, blocked contacts |
| `w:sync:app:state` | app-state sync (contacts, chats, settings) |
| `w:biz`, `w:biz:catalog` | business profile / catalog |
| `status` | status/about text |

The actual USync stanza (`Socket/socket.js`):

```js
const iq = {
    tag: 'iq',
    attrs: { to: 's.whatsapp.net', type: 'get', xmlns: 'usync' },
    content: [{
        tag: 'usync',
        attrs: { context, mode, sid, last: 'true', index: '0' },
        content: [
            { tag: 'query', content: [ { tag: 'devices', attrs: { version: '2' } } ] },
            { tag: 'list',  content: [ { tag: 'user', attrs: { jid: '<target>@s.whatsapp.net' } } ] }
        ]
    }]
};
```

The only other real hostname is `mmg.whatsapp.net` (media), not used by this tracker.

---

## 10. Noise vs Signal: two layers of encryption

Two different systems doing two different jobs:

- **Noise** (the Noise Protocol Framework, `Noise_XX`) secures the **pipe** between your
  device and WhatsApp's server — like a TLS tunnel. It stops network eavesdroppers.
- **Signal** (the Signal Protocol) secures each **message end-to-end**, so even
  WhatsApp's servers can't read the content — only the recipient's device can.

```
Your device ──[ Noise tunnel: hides traffic from the network ]──► WA server ──► Recipient
            ──[ Signal-encrypted message: server can't read it ]────────────► only they open it
```

**Noise handshake** (every connection): a Diffie-Hellman key exchange (Curve25519) over
ephemeral keys establishes a shared secret, then AES-GCM encrypts the socket. Ephemeral
keys give **forward secrecy**. You can see the first step in the logs as
`clientHello.ephemeral`.

**Signal pieces:**

- **Identity key** — the device's long-term key pair (its fingerprint).
- **Pre-keys** — one-time keys uploaded in advance (`encrypt` xmlns) so others can start
  a session while you are offline.
- **Double Ratchet** — the message key changes on every message, so a single leaked key
  can't expose past or future messages.

---

## 11. Authentication flow and the link-device QR

1. **Open the tunnel** — connect to `wss://web.whatsapp.com/ws/chat`, run the Noise
   handshake (`ClientHello` → shared secret → encrypted socket). The server does not yet
   know *who* you are.
2. **Pairing refs** — with no saved creds, the server sends short-lived `ref` tokens
   (they rotate ~every 20 s, which is why the QR refreshes).
3. **Build the QR** (`buildPairingQRData`):

   ```js
   'https://wa.me/settings/linked_devices#' +
       [ref, noiseKeyB64, identityKeyB64, advB64, platformId].join(',')
   ```

   | Field | Meaning |
   |-------|---------|
   | `ref` | short-lived server token for this pairing attempt |
   | `noiseKeyB64` | this device's **Noise public key** |
   | `identityKeyB64` | this device's **Signal identity public key** |
   | `advB64` | **ADV** (App Device Verification) public key the phone will sign |
   | `platformId` | which browser/platform this companion claims to be |

   Only **public** keys and a temporary token — no password, no private key.
4. **Phone scans it** — the already-trusted phone reads the public keys and **signs the
   companion's identity key with the phone's identity key**. That signature authorizes
   the device and requires the unlocked phone, which is why devices can't be linked
   remotely.
5. **`pair-success`** — the server sends an `iq ... pair-success` stanza;
   `configureSuccessfulPairing` saves everything into `creds.json` (noise key, identity
   key, registration id, the `account` signature, your JID) and reconnects.
6. **Future connections** — `useMultiFileAuthState` replays `creds.json`; the server
   recognizes the session, no QR. If the session is **revoked or expires** (~14 days
   inactive, or you unlink it), the restore fails with `Connection Failure` and you must
   re-pair. Deleting `auth_info_baileys/` forces a fresh pairing.

> `creds.json` **is** the full linked-device session. Anyone who copies that folder can
> impersonate the device. Keep it private; it is gitignored by default.

---

## 12. Glossary

| Term | Meaning |
|------|---------|
| **RTT** | Round-Trip Time: send-to-ACK delay; the activity signal. |
| **ACK / CLIENT ACK (status 3)** | Device-level delivery receipt; the reply that's timed. |
| **Probe** | A silent delete/reaction to a non-existent message, used to elicit an ACK. |
| **JID** | A WhatsApp address, e.g. `9477...@s.whatsapp.net`; may carry a `:device` suffix. |
| **LID** | A privacy-alias address (`...@lid`) for the same account; hides the number. |
| **Device index** | The number after `:` in a JID; `0` = primary phone, `≥1` = companion. |
| **USync** | "User sync" query (`xmlns:'usync'`) for device lists / contact existence. |
| **Stanza** | One structured node on the socket (`iq`, `message`, `receipt`, …). |
| **Noise** | Transport encryption (device ↔ server tunnel). |
| **Signal** | End-to-end message encryption (device ↔ device). |
| **Identity key** | Long-term device key pair (cryptographic fingerprint). |
| **Pre-keys** | One-time keys uploaded ahead of time for offline session setup. |
| **ADV** | App Device Verification: the key the phone signs to authorize a linked device. |
| **Ephemeral key** | Throwaway per-handshake key; provides forward secrecy. |
| **`creds.json`** | The saved session (keys + authorization signature); the whole identity. |
