<p align="center">
  <a href="https://hekatekey.dev">
    <img src="./assets/hekatekey-banner.png" alt="HekateKey — Auth, delegation, and a kill switch for AI agents" width="100%">
  </a>
</p>

<h1 align="center">HekateKey</h1>

<p align="center">
  <strong>Auth, delegation, and a kill switch for AI agents.</strong><br>
  Open-source identity server in one Apache-2.0 Rust binary over PostgreSQL — post-quantum by default.
</p>

<p align="center">
  <a href="https://hekatekey.dev">Website</a> ·
  <a href="https://hekatekey.dev/docs.html">Documentation</a> ·
  <a href="https://hekatekey.dev/performance.md">Benchmarks vs Keycloak</a> ·
  <a href="https://hekatekey.dev/brand.html">Brand &amp; Press Kit</a> ·
  <a href="mailto:admin@hekatekey.dev">Enterprise &amp; Design Partners</a>
</p>

---

### Built for Autonomous AI Agents, MCP Servers & Regulated APIs

- **Human Sponsor Accountability (`sponsor_user_id`):** Every agent belongs to an active organization member. Offboarding or suspending the sponsor (including via SCIM 2.0) cuts off every agent they own (`401 invalid_client`).
- **Nested Delegation Chains (RFC 8693):** Monotonic scope and RFC 8707 resource narrowing (`user → agent → sub-agent`) recorded in the JWT `act` claim — silent impersonation refused by default.
- **Zero Static Secrets:** Agents register public keys only (`private_key_jwt` + DPoP sender-constrained tokens by default).
- **Human-in-the-Loop Approvals (CIBA + RFC 9396 RAR):** Pause high-risk autonomous actions for out-of-band confirmation on strict-CSP Zero-JS `/approve/{id}` pages.
- **One-Way Cascade Kill Switch:** `POST /organizations/current/agents/{id}/disable` (`200 OK`) immediately blocks the agent and delegated chains at the issuer and RFC 7662 introspection, emitting **CAEP `session-revoked` + RISC `account-disabled`** via SSF.
- **Standards & Post-Quantum Moat:** **815/815** OIDF conformance runs (0 failures), **0.34 s** cold start & **26–98 MiB** RAM vs Keycloak 26.8.4 (**40.4 s**, **650–1,009 MiB**), **67,183 req/s** JWKS (`3.9×`), and native **NIST FIPS 203 & 204** (`X25519MLKEM768`, `ML-DSA-65/87`, `ML-KEM-768`) on constant-time `aws-lc-rs`.

### Why Hekate

Hekate is a Greek goddess of keys, doorways and crossroads. The Orphic Hymn
calls her *kleidouchos*, the one who holds the key. Ovid gives her three faces,
to watch the place where three roads meet. Hesiod says she gives a great catch
easily, and as easily takes it away.

HekateKey is our reading of that story: it keeps the keys, stands where a person,
an AI agent and a service meet, and can take access back. Read the
[full story and its sources](https://hekatekey.dev/brand.html#hekate).

---

<sub>Code is open source under <strong>Apache-2.0</strong>. The <strong>HekateKey</strong> name, <code>hekatekey.dev</code>, and logos are proprietary trademarks — All Rights Reserved. Contact: <a href="mailto:admin@hekatekey.dev">admin@hekatekey.dev</a>.</sub>
