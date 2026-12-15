# Grainless modules

Optional modules for [Grainless](https://github.com/tomhrenouf-blip/grainless), downloaded on
request from the app's Modules tab or with `grainless-cli modules install <id>` (ADR-010).

- `index-v1.json` lists every module version, file, size and SHA-256. `index-v1.json.sig` is its
  detached Ed25519 signature; Grainless refuses an index or file that does not verify.
- Module files are release assets of this repository.

## heif-codecs 1.0.0
HEIC/HEIF reading and writing with libheif 1.23.5, libde265 (decoder) and kvazaar (8-bit encoder).
Free of charge and not sold.

- **Licences**: libheif and libde265 are LGPL-3.0 (shipped as replaceable shared libraries);
  kvazaar is BSD-3-Clause. Licence texts are included with the module (`licenses/`).
- **Source code** of the LGPL libraries, as shipped: libheif v1.23.5
  (https://github.com/strukturag/libheif/tree/v1.23.5) and libde265 as packaged by vcpkg for
  that build (https://github.com/strukturag/libde265). Grainless's module wrapper source:
  https://github.com/tomhrenouf-blip/grainless/tree/main/src/modules/heif. On request the
  exact sources used are provided.
- **Patents**: HEVC is covered by patents licensed by Access Advance. This module is a free,
  non-commercial distribution; macOS and Windows also offer system HEIC codecs that Grainless
  uses by default.
