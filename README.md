# rrdtool

A native Rust implementation of RRDtool by the author of the original C
version. It is not a binding to the C `librrd`.

Planned scope:

- Classic round robin archives, with read access to existing `.rrd` files.
- Perpetual time series: consolidated like round robin archives, but kept
  by age or size limits instead of wrapping.
- An event log with type, severity, comment and expiry. The current status
  of an object is derived from its events, so an expired status disappears
  without extra work.

Status: early development. The API is not usable yet.

The workspace also holds `rrdtool-sys`, raw bindings to the C `librrd`,
used to compare results against the reference implementation.

## Contributing

Bug reports, questions and ideas are welcome as
[issues](https://github.com/oposs/rrdtool-rs/issues). Code contributions are not accepted, and pull
requests are closed automatically. See [CONTRIBUTING.md](CONTRIBUTING.md).

License: MIT.
