---
title: Work
---

[IETF](#ietf) · [Cloudflare](#cloudflare) · [Awards](#awards) · [Code](#code) · [Presentations](#presentations)

At Cloudflare I work on Privacy Pass and bot authentication. At the IETF, I write [specs](#ietf) and chair the [OCM](https://datatracker.ietf.org/wg/ocm/about/) working group.

## IETF

I chair the [Open Cloud Mesh (OCM)](https://datatracker.ietf.org/wg/ocm/about/) working group, standardising federated file sharing across organisations. I co-chaired the W3C [PACT](https://pactworkshop.com/) workshop on private access control. At the IETF, I work on [MOLE](https://datatracker.ietf.org/wg/mole/about/), a proposed working group on using anonymous credentials to manage access, including rate limits, without tracking users across requests.

* [HTTP Message Signatures for Automated Traffic](https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/) — draft-ietf-webbotauth-httpsig-protocol
* [Registry and Signature Agent Card for Web Bot Auth](https://datatracker.ietf.org/doc/draft-meunier-webbotauth-registry/) — draft-meunier-webbotauth-registry
* [Moderation of unLinkable Endorsements (MOLE) Architecture](https://datatracker.ietf.org/doc/draft-jms-mole-architecture/) — draft-jms-mole-architecture
* [MOLE HTTP Transport](https://datatracker.ietf.org/doc/draft-jms-mole-http-transport/) — draft-jms-mole-http-transport
* [MOLE Protocols](https://datatracker.ietf.org/doc/draft-jms-mole-protocols/) — draft-jms-mole-protocols
* [PACE: Capability Management for Agents](https://datatracker.ietf.org/doc/draft-meunier-webbotauth-capacity-management/) — draft-meunier-webbotauth-capacity-management
* [Batched Token Issuance Protocol](https://datatracker.ietf.org/doc/draft-ietf-privacypass-batched-tokens/) — draft-ietf-privacypass-batched-tokens
* [Privacy Pass Reverse Flow](https://datatracker.ietf.org/doc/draft-meunier-privacypass-reverse-flow/) — draft-meunier-privacypass-reverse-flow

More on the [IETF Datatracker](https://datatracker.ietf.org/person/ot-ietf@thibault.uk).

## Cloudflare

* [Support for modern cryptographic algorithms in Workers](https://blog.cloudflare.com/workers-ml-kem-ml-dsa-support/) (2026)
* [Moving past bots vs. humans](https://blog.cloudflare.com/past-bots-and-humans/) (2026)
* [Forget IPs: using cryptography to verify bot and agent traffic](https://blog.cloudflare.com/web-bot-auth/) (2025)
* [Beyond IP lists: a registry format for bots and agents](https://blog.cloudflare.com/agent-registry/) (2025)
* [Anonymous credentials: rate-limiting bots and agents without compromising privacy](https://blog.cloudflare.com/private-rate-limiting/) (2025)
* [Sometimes I cache: implementing lock-free probabilistic caching](https://blog.cloudflare.com/sometimes-i-cache/) (2024)
* [Cloudflare helps verify the security of end-to-end encrypted messages by auditing key transparency for WhatsApp](https://blog.cloudflare.com/key-transparency/) (2024)
* [Privacy Pass: upgrading to the latest protocol version](https://blog.cloudflare.com/privacy-pass-standard/) (2024)
* [Let The Right One In: Attestation as a Usable CAPTCHA Alternative](https://www.usenix.org/conference/soups2022/presentation/whalen) — SOUPS 2022
* [Humanity wastes about 500 years per day on CAPTCHAs. It's time to end this madness](https://blog.cloudflare.com/introducing-cryptographic-attestation-of-personhood/) (2021)

More on the [Cloudflare blog](https://blog.cloudflare.com/author/thibault/).

## Awards

* [Bridging the Privacy and Security Gap Award](https://www.piccasoawards.com/previous-winners) — PICCASO Awards 2025

## Code

* [tlock-rs](https://github.com/thibmeu/tlock-rs) — Rust encryption library for practical time-lock encryption
* [drand-rs](https://github.com/thibmeu/drand-rs) — drand client in Rust
* [age-plugin-simplepq](https://github.com/thibmeu/age-plugin-simplepq) — Simple post-quantum plugin for age
* [age-plugin-hpke](https://github.com/thibmeu/age-plugin-hpke) — HPKE plugin for age
* [http-message-signatures-directory](https://github.com/thibmeu/http-message-signatures-directory) — Proposal for signing bot traffic with per-provider keys
* [ohttp-ts](https://github.com/thibmeu/ohttp-ts) — Oblivious HTTP implementation in TypeScript. Used in [ohttp-relay](https://github.com/thibmeu/ohttp-relay) and [ohttp-gateway](https://github.com/thibmeu/ohttp-gateway)
* [quicvarint](https://github.com/thibmeu/quicvarint) — Variable-length integer encoding from RFC 9000
* [doh-proxy-worker-template](https://github.com/thibmeu/doh-proxy-worker-template) — DNS over HTTPS Cloudflare Worker

## Presentations

* [Oblivious HTTP: When the servers does not want to see your IP](https://passthesalt.ubicast.tv/videos/2026-oblivious-http-when-the-server-does-not-want-to-see-your-ip/) - Pass The Salt 2026
* [Key Transparency: My friends have phone numbers, not public keys](https://passthesalt.ubicast.tv/videos/my-friends-have-phone-numbers-not-public-keys-trimmed/) - Pass The Salt 2024
* [Auditting Key Tranparency](https://www.youtube.com/watch?v=JKkTZJPTh6o) - Real World Crypto 2025
* [Des lampes à lave pour sécuriser Internet](/pdf/lava-lamps.pdf) — Toulouse Tech Meetup, 2024. How lava lamps generate entropy to secure the web.
* [Le développement d'un outil de chiffrement et l'importance de son interface utilisateur](/pdf/capitole-libre.html) — Capitole du Libre, 2023. Building dee and timelock encryption.
