# Trunkshift examples

Sample files and a checklist for access-switch closet cutovers, published by the Trunkshift Team.

- Product: <https://trunkshift.com>
- Kickstarter: <https://www.kickstarter.com/projects/1426868786/trunkshift-switch-cutovers-that-recover-themselves>

[Trunkshift](https://trunkshift.com) plans and runs access-switch refreshes. It snapshots the old
switches, maps endpoints to the new chassis by MAC address instead of assuming cables land on the
same port numbers, pushes the new port configuration in batches, reads each batch back, and rolls
back to the pre-change capture when a check fails.

This repository contains no Trunkshift source code. It holds sanitized, fictional sample data
(an access closet called Example Works, Building 2, IDF-2) that network engineers can read,
adapt for their own change tickets, or paste into Trunkshift.

## The step-locked cutover workflow

In the Trunkshift console, **Start a migration** opens the guided recovery plan. Trunkshift fills in
what it can find, and you confirm each step before the next one runs.

| Step | What happens |
| --- | --- |
| 1. Inventory | Collect every source switch: running config, MAC address table, interface status, PoE usage, VLANs, and software version. Collect the destination chassis and record its identity so the session is confirmed to be the new box. |
| 2. Port mapping | Match each endpoint from the source ports to the destination ports by MAC address. Each destination port is tagged No Change, Will Change, Untouched, MAC Seen, or VLAN Mismatch. You confirm the mapping port by port. |
| 3. Base configuration | Pre-flight checks the destination: VLAN database, DHCP snooping for VLANs that depend on it, policy maps, class maps, and the ACLs they use. Source-only syntax is translated or flagged, and a backup of the destination is taken before changes. |
| 4. Batched cutover | After a person approves, the port configuration is pushed in batches. |
| 5. Read-back and port verification | After each batch the running config is read back and diffed against the intended config, and the moved ports are checked: link up, nothing err-disabled, expected MACs relearned on the expected access or voice VLAN. A mismatch or failed port check halts the run. The recovery sweep then checks every port and lists devices that did not come back. |
| 6. Dead-man rollback | Optionally arm the dead-man safeguard before a run. It sets an on-device rollback timer, so a switch that stops answering reverts to the last good config on its own. A halted run can also be rolled back to the pre-change capture. |

Alongside migration, Trunkshift provides versioned config backups, monitoring and drift checks,
vulnerability scanning against known CVEs, templates, image staging, and change reports exported
as HTML, PDF, CSV, and JSON.

### How Trunkshift reaches private switches

Hosted Trunkshift never connects to private switches directly. The Trunkshift collector runs on a
laptop or jump host inside the management network, reaches switches locally over SSH or through a
serial console server, and only polls the Trunkshift API outbound, so no inbound firewall ports are
opened. Switch passwords stay in an encrypted vault on that machine; jobs carry only the name of a
vault entry. Teams that cannot use a hosted service can run the whole Trunkshift stack on their own
network with Docker Compose.

## Samples

| File | What it is |
| --- | --- |
| [`samples/access-closet-source.cfg`](samples/access-closet-source.cfg) | A pasted show transcript from a fictional legacy access switch (`SW-IDF2-OLD`): running config, MAC address table, interface status, PoE, VLAN brief, and version. Paste it into a source switch in Trunkshift with **Paste show output**. |
| [`samples/port-mapping-example.csv`](samples/port-mapping-example.csv) | A port-mapping worksheet for two source switches (`SW-IDF2-OLD` and `SW-IDF2-B`) consolidating onto one new chassis (`SW-IDF2-NEW`), where cables land on different port numbers. Use it to review or plan a mapping; Trunkshift builds its own mapping from the captured MAC tables. |
| [`samples/pre-change-verification-checklist.md`](samples/pre-change-verification-checklist.md) | A vendor-neutral checklist covering inventory, port mapping, base configuration, batched cutover, recovery sweep and read-back, rollback readiness, and close-out. |

All addresses in the samples are RFC 5737 documentation addresses (`192.0.2.0/24`), and MAC
addresses use the locally administered `02:00:5e` range. Serials and hostnames are fictional.

## Quick start: try the built-in sample test bed

1. Open <https://trunkshift.com> and choose **Create account**.
2. Tick **Load sample data to practice** on the signup form, then create the account. The sample data is clearly labeled and is not a customer network.
3. Choose **Start a migration** to open step 1 of the guided recovery plan, and walk through inventory, port mapping, base configuration, cutover, recovery sweep, and read-back. You confirm each step.
4. To try the sample in this repository, add a source switch to a migration, choose **Paste show output**, and paste the contents of [`samples/access-closet-source.cfg`](samples/access-closet-source.cfg).
5. When you are done practicing, **Settings** has **Remove sample data**, which removes the sample projects and leaves any projects you created.

Sample-data projects push through the built-in sample test bed. Real switches are reached through
the on-prem collector.

## Feedback

Questions, corrections to the samples, and cutover war stories are welcome in this repository's
issues, or by email to the Trunkshift Team at <trunkshifthq@gmail.com>.

## License

[MIT](LICENSE)
