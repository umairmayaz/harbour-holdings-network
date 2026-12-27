# Harbour Holdings - test results

| # | From | Test | Expected | Result | Screenshot |
|---|---|---|---|---|---|
| 1 | Guest PC | Ping finance server | Blocked | Pass | 01 |
| 2 | Guest laptop (Wi-Fi) | Open website | Allowed | Pass | 02 |
| 3 | Staff PC | Ping file server | Allowed | Pass | 03-04 |
| 4 | Staff PC | Ping finance server | Blocked | Pass | 03-04 |
| 5 | Finance PC | Ping finance server | Allowed | Pass | 05-06 |
| 6 | Finance PC | Ping file server | Blocked | Pass | 05-06 |
| 7 | Admin PC | SSH to SW1 | Allowed | Pass | 07 |
| 8 | Staff PC | SSH to SW1 | Blocked | Pass | 08 |
| 9 | Admin PC | See IoT devices | Allowed | Pass | 09 |
| 10 | Guest PC | Open IoT server | Blocked | Pass | 10 |
| 11 | Staff PC | Ping internet | Allowed | Pass | 11 |
| 12 | Visitor PC | Open website | Allowed | Pass | 12 |
| 13 | Visitor PC | Ping website | Blocked | Pass | 13 |
| 14 | Web server | Ping finance server | Blocked | Pass | 14 |

Screenshot 00 shows the problem before the ACLs were added.
