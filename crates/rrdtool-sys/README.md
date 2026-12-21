# rrdtool-sys

Raw FFI bindings to the C `librrd` of RRDtool 1.x.

The native Rust `rrdtool` crate uses them in tests to compare its results
with the reference implementation. Applications should use `rrdtool`.

Status: early development.

The C `librrd` itself is GPL-2.0-or-later. A program that links it must
meet the GPL terms; the `rrdtool` crate does not link it.

License: Apache-2.0.
