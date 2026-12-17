# vigas

Use vigas when you want kid guard on JSON Web Tokens to fail loudly in CI instead of quietly in production.

Kid guard checks for JSON Web Tokens (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/vigas/releases) and [wiki](https://github.com/tahuq/vigas/wiki)

## The problem

Base64url drops padding, so standard base64 decoders may fail. That alone justifies a check. Add the fact that exp, nbf and iat are seconds since the epoch, not milliseconds.

## Setup

```sh
pip install git+https://github.com/tahuq/vigas
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m vigas sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tokens |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Checks

- Alg none must be rejected, or anyone can forge a token.
- The payload is only encoded, not encrypted, unless it is a JWE.
- Clock skew between issuer and verifier needs a small leeway.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

Base64url drops padding, so standard base64 decoders may fail. Exp, nbf and iat are seconds since the epoch, not milliseconds. Alg none must be rejected, or anyone can forge a token. The payload is only encoded, not encrypted, unless it is a JWE. Clock skew between issuer and verifier needs a small leeway. HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Example run

```
[OK] vigas token=1 base64url drops padding, so standard base64 decoders may fai
[WARN] vigas token=2 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] vigas token=3 alg none must be rejected, or anyone can forge a token
[FIXABLE] vigas token=4 the payload is only encoded, not encrypted, unless it is a J
[OK] vigas token=5 clock skew between issuer and verifier needs a small leeway
[OK] vigas token=6 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] vigas token=7 base64url drops padding, so standard base64 decoders may fai
[OK] vigas token=8 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] vigas token=9 alg none must be rejected, or anyone can forge a token
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
