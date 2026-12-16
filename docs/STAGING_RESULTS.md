# Native staging validation on Windows

Tested from a fresh clone of `be1104ce63645eb970807ff430c04ff0f2352cf4`, with Rust 1.100.0.
The subsequent documentation commit changes links and records this result.

| Suite | Passed | Ignored |
| --- | ---: | ---: |
| Windows desktop Companion and Setup | 33 + 80 | 7 |
| Shared Rust input editor | 30 | 0 |
| Android host suites | 5 + 57 | 0 |
| Handset host tests | 9 | 2 |
| Desktop packaging and Windows release fixtures | 11 + 9 | 0 |
| Repository boundary and Apple resource checks | 5 | 0 |
| **Total** | **239** | **9** |

The ignored cases cover opt-in hardware, long walkthroughs and separately supplied release inputs.
The signed-update fixture passed after adding Python cryptography to an isolated test environment.
The iOS dependency graph resolved with Cargo's locked Apple target. Shell syntax checks passed.
No simulator or physical device ran in this Windows pass.

A separate Watch metadata suite had seven passes and one environment error on Windows.
The project version test invokes Apple's plutil. Run all eight again on macOS using
[the handoff](MAC_HANDOFF.md), together with Swift tests, the simulator build and unsigned archive.
No claim is made about signing, TestFlight, App Store Connect access, hardware or the live AutoFill association.
