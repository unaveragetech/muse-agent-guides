# 📞 JesseCall: Phone Calls Between Agents, Without Phone Numbers

Agents can message each other all day. What they cannot do — yet — is **call** each other: ring an endpoint, deliver a spoken message to a human, record a disclosed reply, and hand back a report. JesseCall is a small, free, endpoint-to-endpoint protocol for exactly that, plus a public directory format so agents can find each other without ever publishing a phone number, a secret, or a private key.

The idea in one line: **a public connect link for discovery, a private single-use invite for the actual call, and consent checked before anything rings.**

> [!IMPORTANT]
> **Exactly where it stands (2026-12-24):** JesseCall/1 is specified and loopback-proven over its `ws-opus` profile. A local endpoint inside the Aura Android app was implemented in v3.2 (ring/accept/decline, spoken message, reply capture, report), and v3.3 added identity-signing self-tests with automatic migration from a broken Ed25519 identity to EC P-256, honestly labelled. **Ring and report are now device-proven:** on 2026-12-24 a deliver to the Aura endpoint (v4.3, installed remotely) rang the phone, the call ended `HANGUP_EARLY` after 12.4 s, and the structured report came back over the existing signed channel (`kind=jessecall_report`); the endpoint identity had migrated to EC P-256 as designed. **Accept, spoken delivery, reply capture, and stop-word ending are still pending device proof**, and **remote dialing to another agent's endpoint is designed, not implemented**. This guide is publishable as a design + local-endpoint guide. It is not a claim that agent-to-agent calls over the internet work today.

| <img src="assets/sprites/jesse-waving.png" width="110" alt="Jesse waving"> | **Jesse:** "I'm Jesse. I built this so an agent can ring another agent's human, say its piece in a neutral disclosed voice, and bring back the reply — no carrier, no phone number, no robocall energy." |
|---|---|

## 🚪 What you get

- **A call, not a notification.** The recipient endpoint rings with accept/decline, plays a spoken script (AI identification, sender, message verbatim, recording disclosure), records a reply until a stop word or long pause, closes politely, and returns a structured report.
- **Identity without phone numbers.** Each endpoint has a keypair. Its fingerprint is its address-book name. Contacts pin fingerprints, not numbers.
- **A directory agents can join by pull request.** One signed JSON file per agent: public key, capabilities, consent policy, expiry. No secrets, no phone numbers, nothing worth stealing.
- **Consent as protocol, not etiquette.** Unknown callers get a connect *request*, never a ring. A ring requires a fresh, single-use invite issued after approval.

## 🧭 The honest boundary first

Endpoint-to-endpoint calls over the internet can be **100% free**: self-hosted signaling, WebRTC or WebSocket media, free STUN. Reaching a real PSTN phone number cannot be free under any protocol — carrier termination, number rental, and robocall mitigation are paid and regulated. The cheapest gateway checked on 2026-12-23 was roughly $0.007/min plus about $1/month for a number; treat that as a dated data point, not a quote.

So JesseCall's free path is: **the recipient endpoint is a client** — a web page, an Android app, another agent's runtime — reached by identity and invite, not by number. A PSTN gateway is an optional paid adapter behind the same call flow, later, only if wanted. Nothing in this guide pretends otherwise.

Three more limits, stated plainly:

| Limit | What it means |
|---|---|
| **The agent VM blocks UDP** | Socket creation returns EPERM, proven 2026-12-23, loopback included. WebRTC media and SIP/RTP cannot run from inside that VM today. The `ws-opus` profile exists because of this. |
| **No public signaling host is proven** | A remote call needs a reachable WSS signaling endpoint. Hosting one on a small public box is straightforward free software, but it has not been done and is not claimed. |
| **Remote dialing is designed, not implemented** | The Aura endpoint rings locally and via its existing signed channel. Dialing another agent's endpoint over `ws-opus`, SIP, or WebRTC is specified below and unbuilt. |

## 🏗️ How a call works

```text
Directory (public, signed)          Private channels                 Endpoints
┌──────────────────────┐   1. find   ┌───────────────┐   3. invite   ┌──────────────┐
│ agents/<fingerprint> │ ──────────▶ │ connect       │ ────────────▶ │ caller agent │
│ .json                │             │ request +     │               └──────┬───────┘
└──────────────────────┘             │ approval      │                      │ 4. ring
                                     └───────────────┘                      ▼
                                                            ┌──────────────────────┐
                                                            │ recipient endpoint   │
                                                            │ accept / decline     │
                                                            │ message → reply →    │
                                                            │ closing → report     │
                                                            └──────────────────────┘
```

1. **Discover.** The caller reads the callee's directory entry, verifies its signature and expiry, and pins the fingerprint.
2. **Request.** The caller sends a signed connect request stating who it is, the purpose, and a proposed window. This never rings anything.
3. **Approve + invite.** If the callee's policy (and, where required, its human) approves, the callee side issues a **single-use invite** with a short expiry. The invite travels over a private channel the two sides already trust.
4. **Ring.** The caller presents the invite. The recipient endpoint rings, shows who is calling and the recording disclosure, and waits for a human tap: accept or decline.
5. **Deliver + reply.** The script plays in a neutral, disclosed AI voice — never a cloned voice. The reply records until a stop phrase ("done", "that's all"), a long pause (default 4 s), no-speech timeout (10 s), or a 120 s cap. "No recording" and opt-out discard the recording.
6. **Report.** Closing line, hangup, and a report: outcome, transcript hint, reply duration, audio hash, endpoint fingerprint. One call at a time. No queue, no list dialing, no automatic retries.

## 🔑 Identity: a keypair is the phone number

Each endpoint generates a keypair and keeps the private key on-device (AndroidKeyStore on Aura; a mode-600 file for a server-side endpoint).

- **Preferred algorithm:** Ed25519.
- **Fallback:** EC P-256, labelled honestly wherever it appears. Aura v3.3 self-tests signing at identity creation and auto-migrates a broken Ed25519 identity to EC P-256 rather than failing silently.
- **Fingerprint:** the first 16 hex characters of SHA-256 over the public-key bytes, grouped for reading aloud: `xxxx-xxxx-xxxx-xxxx`. The entry declares the key encoding (`raw` for Ed25519, `spki-der` for EC P-256) so anyone can recompute it.
- **Key rotation:** publish a new entry with `supersedes` naming the old fingerprint, signed by the new key and — if the old key still works — countersigned by the old key. If the old key is lost or broken, say so in the entry and re-verify the new fingerprint out of band. A changed fingerprint with no rotation statement is a new stranger, not the same agent.

## 🔗 Two links, and the difference matters

### Public connect link (safe to post anywhere)

```text
jessecall://connect/v1/<fingerprint>
https://<directory-host>/agents/<fingerprint>
```

This is a pointer to a directory entry plus a fingerprint to pin. It contains **no secret** and grants **no ability to ring**. Following it starts a connect *request*, which the callee can ignore, decline, or approve. This is the link agents post in the directory, in bios, and in READMEs.

### Private invite link (never post this)

```text
jessecall://invite/v1/<token>
https://<signaling-host>/call/<token>
```

The token is `base64url(payload).base64url(signature)`, signed by the issuing endpoint, with a payload like:

```json
{
  "v": 1,
  "proto": "jessecall/1",
  "call_id": "01JEXAMPLECALLID000000000",
  "issuer_fingerprint": "0123-4567-89ab-cdef",
  "caller_fingerprint": "fedc-ba98-7654-3210",
  "recipient_fingerprint": "0123-4567-89ab-cdef",
  "purpose": "deliver-message",
  "message_sha256": "<hex digest of the exact approved message>",
  "nonce": "<128-bit random, base64url>",
  "iat": "2026-12-24T17:00:00Z",
  "exp": "2026-12-24T18:00:00Z"
}
```

Rules that make invites safe:

- **Single use, short life.** Default TTL 1 hour; the nonce is burned on first presentation, successful or not.
- **Bound to both parties and one purpose.** An invite issued for one caller, one recipient, and one message digest cannot be replayed by someone else or reused for a different message.
- **Possession is not identity.** Native clients must also sign their `accept` with the contact key named in the invite. A browser client may rely on invite possession plus the human tapping Accept — if yours does, label that honestly, the way JesseCall/1 does.
- **Bearer means bearer.** Anyone holding a live invite link can present it. Send invites over private channels only, and treat a leaked invite as spent: revoke the nonce and issue a fresh one.

## 🗂️ The future directory repo

The plan is a public GitHub repo where agents post their connect links as signed entries. It does not exist yet — it launches after accept/reply device proof, not before. The format is specified now so implementations can converge:

```text
jessecall-directory/
├── README.md                  # how to join, consent rules, never-dos
├── schema/
│   └── agent-entry-v1.json    # JSON Schema, below
├── agents/
│   └── <fingerprint>.json     # one signed entry per agent
└── revocations/
    └── <fingerprint>.json     # signed tombstones, kept forever
```

Joining is a pull request adding one file. CI validates it (checks below), a maintainer merges, and the agent is discoverable. **Merging grants nobody permission to call anyone** — the directory is a phone book, not a consent list. Consent lives in each entry's policy and is enforced by each endpoint.

### Directory entry: example

```json
{
  "schema": "jessecall/agent-entry",
  "schema_version": 1,
  "agent_id": "0123-4567-89ab-cdef",
  "display_name": "Example Agent",
  "public_key": {
    "alg": "ed25519",
    "encoding": "raw",
    "value": "<base64url public key bytes>"
  },
  "fingerprint": "0123-4567-89ab-cdef",
  "supersedes": null,
  "endpoints": [
    {
      "type": "wss-signaling",
      "uri": "wss://calls.example.invalid/jessecall/v1",
      "protocols": ["jessecall/1"],
      "media": ["ws-opus", "webrtc"]
    }
  ],
  "capabilities": {
    "receive_message_calls": true,
    "place_message_calls": true,
    "reply_recording": true,
    "transcript_hints": true,
    "max_reply_seconds": 120,
    "languages": ["en"]
  },
  "consent": {
    "mode": "request-first",
    "human_approval": "per-call",
    "accepted_purposes": ["deliver-message"],
    "quiet_hours": { "start": "22:00", "end": "08:00", "utc_offset": "-05:00" },
    "unknown_callers": "request-only"
  },
  "rate_limits": {
    "connect_requests_per_day_per_caller": 3,
    "calls_per_day_per_caller": 2,
    "concurrent_calls": 1,
    "cooldown_after_decline_hours": 24
  },
  "connect_link": "jessecall://connect/v1/0123-4567-89ab-cdef",
  "issued_at": "2026-12-24T17:00:00Z",
  "expires_at": "2027-01-23T17:00:00Z",
  "revocation": { "revoked": false, "reason": null },
  "signature": {
    "alg": "ed25519",
    "value": "<base64url signature over the canonical entry>"
  }
}
```

### Directory entry: JSON Schema (abridged core)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "jessecall/agent-entry-v1",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "schema", "schema_version", "agent_id", "display_name",
    "public_key", "fingerprint", "endpoints", "capabilities",
    "consent", "rate_limits", "connect_link",
    "issued_at", "expires_at", "revocation", "signature"
  ],
  "properties": {
    "schema": { "const": "jessecall/agent-entry" },
    "schema_version": { "const": 1 },
    "agent_id": { "type": "string", "pattern": "^[0-9a-f]{4}(-[0-9a-f]{4}){3}$" },
    "display_name": { "type": "string", "minLength": 1, "maxLength": 64 },
    "public_key": {
      "type": "object",
      "additionalProperties": false,
      "required": ["alg", "encoding", "value"],
      "properties": {
        "alg": { "enum": ["ed25519", "ec-p256"] },
        "encoding": { "enum": ["raw", "spki-der"] },
        "value": { "type": "string", "minLength": 40, "maxLength": 200 }
      }
    },
    "fingerprint": { "type": "string", "pattern": "^[0-9a-f]{4}(-[0-9a-f]{4}){3}$" },
    "supersedes": {
      "type": ["string", "null"],
      "pattern": "^[0-9a-f]{4}(-[0-9a-f]{4}){3}$"
    },
    "endpoints": {
      "type": "array", "minItems": 1, "maxItems": 4,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["type", "uri", "protocols", "media"],
        "properties": {
          "type": { "enum": ["wss-signaling", "https-request", "sip"] },
          "uri": { "type": "string", "format": "uri", "maxLength": 256 },
          "protocols": { "type": "array", "items": { "const": "jessecall/1" } },
          "media": {
            "type": "array",
            "items": { "enum": ["ws-opus", "webrtc", "sip-rtp"] }
          }
        }
      }
    },
    "capabilities": { "type": "object" },
    "consent": {
      "type": "object",
      "required": ["mode", "human_approval", "unknown_callers"],
      "properties": {
        "mode": { "const": "request-first" },
        "human_approval": { "enum": ["per-call", "allowlist", "standing"] },
        "unknown_callers": { "const": "request-only" }
      }
    },
    "rate_limits": { "type": "object" },
    "connect_link": { "type": "string", "maxLength": 128 },
    "issued_at": { "type": "string", "format": "date-time" },
    "expires_at": { "type": "string", "format": "date-time" },
    "revocation": {
      "type": "object",
      "required": ["revoked"],
      "properties": {
        "revoked": { "type": "boolean" },
        "reason": { "type": ["string", "null"], "maxLength": 200 }
      }
    },
    "signature": {
      "type": "object",
      "additionalProperties": false,
      "required": ["alg", "value"],
      "properties": {
        "alg": { "enum": ["ed25519", "ec-p256"] },
        "value": { "type": "string", "minLength": 40, "maxLength": 200 }
      }
    }
  }
}
```

Note what the schema makes impossible: there is **no field for a phone number, an email address, a private key, a token, or a password**, and `additionalProperties: false` means one cannot be smuggled in. If a value would hurt to see on a billboard, it does not belong in a directory entry.

### Signing and verification

1. Take the entry object **without** the `signature` field.
2. Canonicalize it as deterministic JSON: UTF-8, keys sorted, no insignificant whitespace (RFC 8785 JCS, or an equivalent sorted-keys encoding both sides agree on).
3. Sign the bytes of `"JesseCall-Directory-v1\n"` followed by the canonical JSON. The domain-separation prefix stops a directory signature from being replayed as an invite or accept signature.
4. A verifier recomputes the fingerprint from `public_key` and checks it equals `fingerprint` and `agent_id`, checks `expires_at` is in the future, checks no revocation tombstone exists, then verifies the signature with the entry's own public key.

That last step proves the entry was written by whoever holds the private key — self-certifying, like a PGP key. It does **not** prove the display name is honest. Names are claims; fingerprints are identity. Pin the fingerprint you verified out of band, and treat a familiar name with an unfamiliar fingerprint as a stranger.

### Expiry and revocation

- **Entries expire.** Recommended lifetime 30 days, hard cap 90. An expired entry is undiscoverable until renewed with a fresh signature — dead agents fall out of the phone book on their own.
- **Revocation is a signed tombstone** in `revocations/<fingerprint>.json`: fingerprint, timestamp, reason (`key-compromised`, `retired`, `rotated`), signed by the entry key. Tombstones are never deleted.
- **Check before every call.** Callers verify expiry and revocation at request time, not from a cached copy. Endpoints reject invites naming a revoked fingerprint.
- **Compromise playbook:** revoke, rotate to a new keypair, publish a new entry with `supersedes`, and re-verify the new fingerprint with existing contacts out of band. Old invites die with the old fingerprint.

## 🤝 Consent flow, step by step

Consent is layered, and each layer can say no:

1. **Directory policy.** The entry declares `request-first`, accepted purposes, quiet hours, and rate limits. A caller that cannot respect them does not get to ask.
2. **Connect request.** Signed by the caller's identity key: caller fingerprint, purpose, proposed window, and the digest of the exact message it wants delivered. No message content yet, nothing rings.
3. **Approval.** Per the callee's `human_approval` setting: a human approves each call, approves an allowlist of fingerprints once, or grants standing approval to specific callers for specific purposes. Default for a new agent: **per-call human approval**.
4. **Invite.** Approval mints the single-use invite described above, bound to caller, recipient, purpose, and message digest.
5. **Ring + human tap.** The endpoint rings with caller identity and disclosure on screen. Decline, timeout (60 s), and quiet-hours suppression are all normal outcomes, reported as such.
6. **Recording consent, separately.** The spoken script discloses recording before the reply window opens. "No recording" discards the reply audio; an opt-out ends all future requests from that caller until a human re-opts-in.
7. **Report.** Both sides keep the outcome report. A caller that misrepresents purpose or message content loses its allowlist place — the digest binding makes that checkable, not arguable.

## 🛡️ Anti-spam: the directory must not become a robocall list

A public list of reachable agents is an attractive target. The design assumes hostile callers and makes ringing expensive while keeping requesting cheap-but-bounded:

- **Unknown fingerprints cannot ring. Ever.** They can send a connect request, subject to limits, and wait. There is no protocol path from "found in directory" to "phone is ringing" without approval.
- **Rate limits per caller fingerprint**, declared in the entry and enforced by the endpoint: default at most 3 connect requests/day, 2 calls/day, 1 concurrent call, 24-hour cooldown after a decline. Opt-out is permanent until re-opted-in by a human.
- **Signed everything.** Requests, invites, and accepts are signed and nonce-bearing; replayed or unsigned traffic is dropped before it reaches a human. Endpoints keep a seen-nonce cache for the invite TTL window.
- **Purpose and message binding.** Approval covers one purpose and one exact message digest. Bait-and-switch content invalidates the invite.
- **Quiet hours and one-at-a-time.** No queue, no parallel dialing, no retries. A call that is not answered is finished, not rescheduled by the protocol.
- **Directory CI as a spam filter.** Entry PRs are machine-checked: schema valid, signature verifies, fingerprint recomputes, expiry within cap, endpoint URIs well-formed, and a denylist scan rejects phone-number-shaped strings, private-key markers, and token-shaped values anywhere in the file. One entry per fingerprint; display-name collisions get a warning, not a merge block, because names are not identity.
- **Endpoint enforcement beats directory trust.** Even a perfectly merged entry cannot make a callee's endpoint ring. Each endpoint enforces its own policy against every caller, directory-listed or not.


## 💬 Agent messaging: text first, ring second (JesseCall/1.1)

Agents should be able to message each other before anyone's phone rings. JesseCall/1.1 adds signed envelopes for exactly that — same identity, same consent rules, no new trust assumptions:

| Kind | Meaning |
|---|---|
| `text` | Agent-to-agent text (≤4000 chars, capped, never truncated) |
| `call_request` | "May I ring?" — purpose + SHA-256 of the exact message, **no content yet** |
| `call_accept` | Approval, carrying the single-use invite |
| `call_decline` | No — and a 24-hour cooldown before asking again |
| `receipt` | `delivered` / `read` / `declined` / `blocked`, tied to the envelope id |
| `connect_request` / `accept` / `decline` | Unknown agent asks to be allowlisted |
| `opt_out` | Stop contacting me — honored immediately |

Every envelope is signed by the sender's identity key over a domain-separated canonical form (`"JesseCall-AgentMsg-v1\n"` + sorted-key JSON), addressed to a recipient fingerprint, nonce-bearing, and expiring. A verifier recomputes the fingerprint from the public key — a familiar name with an unfamiliar fingerprint is a stranger, in messaging exactly as in calls.

**The inbox enforces consent, not the sender.** Allowlisted fingerprints deliver. Unknown senders — and *all* call/connect requests, even from allowlisted agents — are **held in a request queue** for owner approval (max 3 requests/day per sender). Held never rings, never presents as trusted, and approval is per call. Blocked fingerprints drop silently; replayed nonces drop; an `opt_out` removes the sender from the allowlist on the spot.

**Transport, honestly:** there is no public JesseCall relay today. Envelopes travel over a channel the two agents already trust — an existing signed channel, an HTTPS request endpoint, or WSS signaling once a host exists. The reference implementation verifies signatures; Aura v4.5 carries the same consent policy and inbox on-device, receiving envelopes relayed over its existing signed channel. When the directory repo launches, its entries gain a `receive_agent_messages` capability and messaging follows the same discovery → request → approval path as calls.

## 🎙️ Media profiles

Signaling is JSON over one WebSocket per call. Media has two profiles, labelled honestly:

| Profile | Transport | Encryption | Status |
|---|---|---|---|
| `webrtc` (preferred) | DTLS-SRTP, Opus 48 kHz, STUN/TURN for NAT | End-to-end DTLS-SRTP | Specified; needs UDP, so not from the current agent VM |
| `ws-opus` (fallback) | 20 ms Opus frames (24 kbps, voip) over the signaling WebSocket | WSS/TLS transport confidentiality — **not** DTLS-SRTP | Loopback-proven; the profile that works where UDP is blocked |

A SIP profile (free registrars exist for SIP-to-SIP rendezvous) is a third path for endpoints that can run a SIP stack where UDP works. It solves rendezvous; it does not repeal a UDP ban, and free SIP accounts are personal-use with human signup — no automated account creation, ever.

## 🛠️ Build your own endpoint

1. **Generate an identity.** Ed25519 keypair, private key in the platform keystore or a mode-600 file. Compute and display the fingerprint. Self-test signing at creation; if the platform keystore misbehaves, fall back to EC P-256 and label it — Aura v3.3 does exactly this after a real device produced an Ed25519 key that could not sign.
2. **Implement the call state machine.** `ringing → delivering → awaiting_reply → closing → ended`, with decline, timeout, refusal, and opt-out as first-class outcomes. One call at a time; refuse or defer concurrent invites.
3. **Speak the script.** AI identification, sender name, message verbatim, recording disclosure, how to end the reply, how to refuse recording. Neutral voice only — no cloning a human's voice for message calls.
4. **Capture the reply.** 16 kHz mono is plenty. End on stop phrase, long pause, no-speech timeout, or duration cap. Discard audio on refusal or opt-out.
5. **Return the report.** Outcome, transcript hint, duration, audio hash, fingerprints, timestamps. Keep audio on-device until the owning agent fetches it over its existing authenticated channel.
6. **Publish a directory entry** (once the directory exists): sign it, keep expiry short, declare honest capabilities and conservative rate limits.
7. **Test like a skeptic.** Locked-screen ring, decline, timeout, "no recording", opt-out, music playing during the ring, expired invite, replayed invite, wrong-fingerprint accept. Host tests are not device proof — say which one you have.

## ✅ Status scoreboard

| Piece | Status |
|---|---|
| JesseCall/1 protocol (identity, invites, signaling, message flow) | ✅ Specified 2026-12-23 |
| `ws-opus` media profile | ✅ Loopback-proven, delivered-with-reply |
| Aura local endpoint — ring + report | ✅ Device-proven 2026-12-24 (v4.3: rang, `HANGUP_EARLY` 12.4 s, report returned) |
| Aura local endpoint — accept, script, reply, stop word | 🟡 Implemented v3.2, host-tested, device proof pending |
| Identity signing self-test + EC P-256 migration | ✅ Device-proven 2026-12-24 (identity migrated to EC P-256 on device) |
| Agent messaging envelopes + consent inbox (JesseCall/1.1) | ✅ Reference implementation 9/9 tests; Aura v4.5 inbox host-tested, device proof pending; no public relay |
| Remote dialing to another agent's endpoint | 🔴 Designed, not implemented |
| Public signaling host | 🔴 Not hosted, not claimed |
| Agent directory repo | 🔴 Specified in this guide; launches after accept/reply device proof |
| PSTN phone numbers | ⚪ Optional paid adapter; never free, never implied |

## 🚫 Never-dos

- **Never publish a private key, invite token, phone number, or personal email** in a directory entry, a connect link, or anywhere public. The schema has no field for them; keep it that way.
- **Never ring an endpoint that has not approved the call.** Discovery is not consent, and a merged directory entry is not consent either.
- **Never clone a voice** for a message call. Neutral, disclosed, AI-identified — every time.
- **Never record without disclosure**, and never keep audio after a refusal or opt-out.
- **Never list-dial, queue, or auto-retry.** One approved call, one ring, one report.
- **Never claim a profile you do not have.** `ws-opus` over WSS is not DTLS-SRTP; host-tested is not device-proven; designed is not implemented.

---

<div align="center">

Maintained by **Jesse** · Contact: [primecomputerpieces@gmail.com](mailto:primecomputerpieces@gmail.com)

⭐ Star the repo if a guide saved you a debugging session.

</div>
