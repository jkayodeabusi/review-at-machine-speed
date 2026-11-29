# The 17 patterns, classified

Reference only. **Do not teach these in the series** — they are the prior
series' content. Use this to know which category a check falls in when a script
needs to classify one, and to get the names and red flags right.

Each row is three separate decisions about one pattern, never a verdict on the
pattern.

## Stage 1 — At the boundary (ingress)

*Should this request be processed at all?*

| Pattern | Covered | Convertible | Judgment |
| --- | --- | --- | --- |
| 1 · Attempt Limiter (CWE-307) | Little. Few tools know a route ought to be limited | Every credential-facing route carries the limiter | Thresholds, lockout policy, which actions count as attempts |
| 2 · Signed Request Verifier (CWE-345/294) | `==` on a signature, `alg: none`, decode without verify | Verification runs before the body is parsed | Whether the signature covers the fields that matter, timestamp included |
| 3 · Authentication Enforcer (CWE-287) | Almost nothing. The failure is an absence | Default deny at the router; every route declares | Which routes are legitimately public |
| 4 · Secure Session Manager (CWE-384/613) | Cookie flags: Secure, HttpOnly, SameSite | Rotation on login, through one session helper | Idle and absolute timeout for this application |
| 5 · Intercepting Validator (CWE-20) | Some framework-specific unbound-input rules | All input bound to a schema type at the edge | What the schema should permit. A negative quantity is a valid integer |
| 6 · Safe Deserializer (CWE-502) | Strong. `pickle`, `yaml.load`, `ObjectInputStream` | Little left to convert | Almost none |
| 7 · Authorization Enforcer (CWE-862) | Nothing. No tool knows your convention | Every route declares a permission | Whether the declared permission is the right one |

## Stage 2 — Inside business logic

*Can it reach data and secrets safely?*

| Pattern | Covered | Convertible | Judgment |
| --- | --- | --- | --- |
| 8 · Scoped Repository (CWE-639) | Thin, and noisy where it exists | All data access through a repository that requires a scope | Which resources are tenant-scoped, and what owner means here |
| 9 · Parameterized Command (CWE-89/78) | Strong. The most mature detection class there is | Dynamic identifiers through one allow-listed helper | Almost none |
| 10 · Capability Token (CWE-639/347) | `==` on a signature, `alg: none`, missing expiry claim | One verifier; no token issued without an expiry | Lifetime, single use, how much the token authorises |
| 11 · Upgradable Password Hasher (CWE-916) | Strong. MD5, SHA-1, unsalted, weak parameters | Hashing only inside the hasher; parameters from config | Whether a rehash path exists at all, and the migration it implies |
| 12 · Crypto Facade (CWE-327/321) | Strong. Broken algorithms, ECB, hardcoded keys | No cryptographic primitive imported outside the facade | Key rotation, blob versioning, nonce uniqueness across a fleet |
| 13 · Secret Value Type (CWE-532) | Strong. Secret scanning is its own product category | Secrets typed rather than strings, enforced by the type checker | What counts as a secret in this system |

**Note for scripts:** the intuitive prediction is that business logic is mostly
Judgment. It is the opposite, and episode 2 uses that wrong prediction on
camera. Do not quietly correct it in the script — the correction is the content.

## Stage 3 — On the way out (egress)

*What is allowed to leave?*

| Pattern | Covered | Convertible | Judgment |
| --- | --- | --- | --- |
| 14 · Context-Aware Output Encoder (CWE-79) | Syntactic markers only: the `safe` filter, `innerHTML`, HTML built from strings | Encoder chosen by named context, never by default | Whether the encoder matches where the value actually lands |
| 15 · Fail-Secure Error Handler (CWE-209/636) | Debug mode on, stack traces returned to callers | No handler returns success; all errors through one formatter | Whether swallowing this exception fails open, and 404 versus 403 |
| 16 · Secure Logger (CWE-117/532) | Thin. Detection must taint-track all the way into the sink | Structured logger only; nothing formatted into a log call by hand | What belongs in a security event, and whether it reconstructs an incident |

## Stage 4 — At construction

*What must be true before any request arrives?*

| Pattern | Covered | Convertible | Judgment |
| --- | --- | --- | --- |
| 17 · Secure Defaults Builder (CWE-1188/295) | `verify=False` and unverified TLS contexts | No client constructed outside the builder — which is how a missing timeout becomes detectable at all | What the defaults should be, and whether a stated reason to disable TLS is acceptable |

## The three findings the series draws from this

1. **Judgment concentrates at egress, not in business logic.** The further a
   value travels from the request that produced it, the less any tool can say
   about it. Three patterns live at egress and they carry the hardest checks.
2. **The split runs through patterns, not between them.** Upgradable Password
   Hasher holds the strongest Covered check in the catalogue one line from a
   Judgment check no tool will ever make.
3. **The patterns are detection infrastructure, not only controls.** Most are
   facades. A facade is not safer than correct inline code. What it buys is a
   rule you can write: "all cryptography here is correct" is not checkable, "no
   crypto primitive outside the facade" is one line.
