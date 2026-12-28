# vqm0.lol whitelist

Hashed machine whitelist for the vqm0 launcher. Entries are
`sha256("vqm0-whitelist-v1\n" + hwid + "|" + os_token)` — no plaintext HWID,
OS, IP or account data is stored here.

`whitelist.sha256` is fetched by the launcher before the UI opens.
