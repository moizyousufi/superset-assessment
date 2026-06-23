# Remediation Backlog — Identified for Autonomous Remediation

This document records the issues identified in this fork that are slated for
**autonomous remediation via Devin**, orchestrated by the
[Sentinel](https://github.com/moizyousufi/devin-sentinel) pipeline.

- **Source:** `pip-audit` scan of [`requirements/base.txt`](requirements/base.txt)
- **Scan date:** 2026-06-22
- **Label:** Each item is filed as a GitHub issue carrying the `devin-remediate`
  label. Sentinel watches for that label, dispatches a Devin session per issue,
  and Devin opens a remediation PR that closes the issue.

> These are **real advisories** flagged against the dependencies currently pinned
> in this fork — not synthetic examples.

---

## Summary

| # | Package | Pinned | Advisory | Fixed in | Severity | Status |
|---|---------|--------|----------|----------|----------|--------|
| 1 | `flask` | 2.3.3 | GHSA-68rp-wp8r-4726 (CVE-2026-27205) | 3.1.3 | High | `devin-remediate` |
| 2 | `pyjwt` | 2.12.0 | PYSEC-2026-179 (CVE-2026-48526) | 2.13.0 | High | `devin-remediate` |
| 3 | `pyjwt` | 2.12.0 | PYSEC-2026-176 (CVE-2026-48523) | 2.12.1 | High | `devin-remediate` |
| 4 | `pyjwt` | 2.12.0 | PYSEC-2026-175 (CVE-2026-48522) | 2.13.0 | Medium | `devin-remediate` |
| 5 | `pyjwt` | 2.12.0 | PYSEC-2026-177 (CVE-2026-48524) | 2.13.0 | Medium | `devin-remediate` |
| 6 | `pyjwt` | 2.12.0 | PYSEC-2026-178 (CVE-2026-48525) | 2.13.0 | Medium | `devin-remediate` |
| 7 | `paramiko` | 3.5.1 | GHSA-r374-rxx8-8654 (CVE-2026-44405) | _no release yet_ | Medium | needs review |

The five `pyjwt` advisories collapse into a **single upgrade to `2.13.0`**, which
is the kind of consolidation an autonomous agent handles well.

---

## Details

### 1. `flask` 2.3.3 — missing `Vary: Cookie` on some session access
**GHSA-68rp-wp8r-4726 / CVE-2026-27205 — fixed in 3.1.3**

When the `session` object is accessed, Flask should set the `Vary: Cookie`
response header so caches don't serve a logged-in user's response to others.
Some access patterns (e.g. the Python `in` operator) were overlooked, so a
shared/proxy cache could leak session-specific responses across users.

**Remediation:** upgrade `flask` to `>= 3.1.3`. A Flask major bump may ripple
into Superset's app factory / extensions — exactly the breakage an agent should
investigate and fix, not just the version pin.

---

### 2–6. `pyjwt` 2.12.0 — five JWT verification weaknesses
**PYSEC-2026-175/176/177/178/179 — fixed in 2.13.0** (one, CVE-2026-48523, in 2.12.1)

The 2.12.0 pin is affected by a cluster of JWT verification issues, including:
- **CVE-2026-48526** — HMAC algorithm confusion: an attacker can use the issuer
  public key as the HMAC secret (key-type not validated).
- **CVE-2026-48523** — algorithm allow-list bypass when decoding with a `PyJWK`
  key (signature verified with the key's bound alg, not the header alg).
- **CVE-2026-48522 / 48524** — `PyJWKClient` SSRF / unbounded outbound requests
  driven by attacker-controlled `kid` / `jku` values.
- **CVE-2026-48525** — detached-payload (`b64:false`) decode ordering flaw.

**Remediation:** a single upgrade to `pyjwt >= 2.13.0` resolves all five.
Superset uses JWT for guest-token / embedded auth, so the agent should verify
those flows still pass after the bump.

---

### 7. `paramiko` 3.5.1 — SHA-1 still allowed in `rsakey.py`
**GHSA-r374-rxx8-8654 / CVE-2026-44405 — no released fix as of scan date**

Paramiko (through 4.0.0, before commit `a448945`) still permits the SHA-1
algorithm for RSA keys.

**Remediation:** no published release contains the fix yet. Tracked here for
visibility; the agent should report `not_needed`/`blocked` with this rationale
rather than force an upgrade. Revisit once a patched release ships — a good
example of where the agent's judgment (don't open a bad PR) matters.

---

## How these get remediated

```
pip-audit (this file's source)
      │  finds advisory
      ▼
GitHub issue  ──labeled devin-remediate──►  Sentinel orchestrator
                                                  │  POST /v1/sessions
                                                  ▼
                                            Devin session
                                                  │  upgrade + fix breakage + tests
                                                  ▼
                                            Pull request (Closes #<issue>)
```

See the [Sentinel repository](https://github.com/moizyousufi/devin-sentinel) for
the orchestration code and the live remediation dashboard.
