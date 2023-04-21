# Build
- Complete build: `./build-infer.sh [all] [-y]` and `make -j [BUILD_MODE=opt/dev-noerror]`
- Only setup Opam: `./build-infer.sh --only-setup-opam [-y]`
---
- Complete compilation of source files: `make -j -C infer/src [BUILD_MODE=opt/dev-noerror]`
- Compilation in bytecode - faster (after the complete): `make byte -j -C infer/src [BUILD_MODE=opt/dev-noerror]`
- Compilation only for types checking - fast (after the complete): `make check -j -C infer/src [BUILD_MODE=opt/dev-noerror]`

# Installation
- Installation: `sudo make install -j [BUILD_MODE=opt/dev-noerror]` and `sudo chown -R $USER .`

# Tests
- Tests: `make test -j NDKBUILD=no [BUILD_MODE=opt/dev-noerror]`
- Atomer's tests: `./infer/tests/atomicity/atomer/run.sh`

# Documentation
- Generate manuals: `make manuals -j [BUILD_MODE=opt/dev-noerror]`
- Generate an OCaml modules documentation: `make doc -j [BUILD_MODE=opt/dev-noerror]`

# Code Formatting
- `parallel ocamlformat -i ::: foo.ml bar.ml ...`

# Analysis
- Full analysis: `infer [run] ... -- ...`
- Capture files for an analysis: `infer capture -- ...`
- The analysis itself: `infer analyze ...`
- Show analysis results: `infer explore`
- Generate results in the HTML format for debugging: `infer -g ... -- ...`