# delaclaw-asr-assets

Static assets for DeLaClaw's on-device "Speak your line" speech recognition (tinyasr).

Self-hosted copies of the files the app downloads on first use: the WebAssembly engine (`web/`) and the speech model packs (`models/`). DeLaClaw pins the SHA-256 of every file and refuses to run bytes that do not match, so this repo is the single controlled source.

Upstream: https://github.com/dkaraush/tinyasr — Apache License 2.0 (see `LICENSE`). The files are byte-identical copies of the upstream ones (verified against the upstream git blob SHAs when copied).
