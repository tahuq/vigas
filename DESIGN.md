# vigas design notes

These design notes explain why vigas keeps its kid guard report sorted, small and free of runtime dependencies.

Goal: kid guard for JSON Web Tokens. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret, so this case is handled explicitly.
