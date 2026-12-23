# Third-party code

This repository is MIT-licensed (`LICENSE`). It started as `tools/prepatch` of
[portmaster-unity](https://github.com/wild1walker/portmaster-unity) (MIT).

## In this repository

| what | where | license |
|---|---|---|
| `guided_astc.c` from portmaster-unity (`setup-rs/vendor/guided_astc`), unchanged | `wasm/vendor/guided_astc/` | MIT, Copyright (c) 2026 wild1walker |
| [fengari-web](https://github.com/fengari-lua/fengari-web) 0.1.4 (Lua in JavaScript, for the ports' patcher questions) | `src/vendor/fengari-web.js` | MIT (`src/vendor/LICENSE.fengari.txt`) |

## Fetched by the build scripts and embedded in the built page

- `wasm/build.sh` compiles `pmucore.wasm` from the release sources of Pillow 12.3.0 (MIT-CMU: `Resample.c`,
  `BcnDecode.c`), astc_encoder_py 0.1.12's ARM astc-encoder (Apache-2.0), texture2ddecoder 1.0.6 (MIT; its
  crunch unpackers: zlib) and lz4 4.4.5's library (BSD-2-Clause), all from PyPI.
- `tools/export_typetrees.py` writes `src/typetrees.json` from UnityPy 1.25.4's class database (MIT).
- `codepatch/build.sh` builds the Cuphead port's codepatch (MIT, wild1walker) with Mono.Cecil 0.11.6 (MIT) and
  the .NET 8 runtime (MIT; its third-party notices: `codepatch/THIRD-PARTY-NOTICES.dotnet.txt`).

Distribute the built page with the license texts of all of these.
