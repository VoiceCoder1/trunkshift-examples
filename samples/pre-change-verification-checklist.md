# Pre-change verification checklist: access-switch closet cutover

A vendor-neutral checklist for moving a wiring closet from old access switches to new ones.
It follows the same order as the Trunkshift guided recovery plan: inventory, port mapping,
base configuration, cutover, recovery sweep, and read-back. Use it on paper, in a change
ticket, or alongside Trunkshift. All names below refer to the fictional closet in
[`access-closet-source.cfg`](access-closet-source.cfg) and [`port-mapping-example.csv`](port-mapping-example.csv).

## 1. Inventory

- [ ] List every source switch being retired and every destination chassis, with hostname, management address, model, site, and closet.
- [ ] Capture each source switch: running config, MAC address table, interface status, PoE usage, VLAN database, and software version.
- [ ] Note the age of each capture. A MAC table captured hours earlier may miss devices that were asleep or unplugged.
- [ ] Record the destination chassis identity (hostname, serial, uptime) so the session you configure is confirmed to be the new box, not a source switch.
- [ ] Record which software version the destination runs and whether any source features need translation.

## 2. Port mapping

- [ ] Do not assume cables land on the same port numbers. Map each endpoint by MAC address, description, and device type.
- [ ] Mark every destination port as one of: no change, will change, untouched, MAC seen, or VLAN mismatch.
- [ ] Flag endpoints seen on more than one source switch so they are counted once.
- [ ] Flag VLANs that exist on only one source switch (for example VLAN 60 on `SW-IDF2-B`) and confirm they exist on the destination.
- [ ] Check the PoE budget per destination slot, including access points that draw close to the slot limit.
- [ ] Have a person confirm the mapping before any configuration is generated.

## 3. Base configuration

- [ ] Confirm the VLAN database on the destination contains every VLAN the mapped ports use.
- [ ] Confirm DHCP snooping is enabled for every VLAN whose port configuration depends on it.
- [ ] Confirm policy maps, class maps, and the ACLs they reference exist on the destination.
- [ ] Confirm the upstream trunks toward the new chassis allow every required VLAN.
- [ ] Remove or translate source-only commands the destination does not accept.
- [ ] Take and verify a backup of the destination configuration before the first change.

## 4. Cutover (batched)

- [ ] Get change approval from a person. Approval is the gate; nothing is pushed before it.
- [ ] Decide whether to arm the dead-man safeguard, and record the rollback timer value.
- [ ] Push the port configuration in batches small enough to troubleshoot.
- [ ] After each batch, read the running config back and diff it against the intended config.
- [ ] After each batch, check the moved ports: link up, no port err-disabled, expected MACs relearned on the expected access or voice VLAN.
- [ ] If a read-back or port check fails, stop. Do not run later batches until the fault is understood.

## 5. Recovery sweep and read-back

- [ ] Walk every mapped port and confirm the endpoint came back.
- [ ] Compare the destination MAC table with the source MAC tables. List source-only MACs (did not come back) and destination-only MACs (appeared after the source capture).
- [ ] Where core switches are available, use ARP to confirm endpoints, with the core MAC table filling gaps.
- [ ] Spot-check a client on a moved access port: DHCP on the right VLAN and reachability to a required service.
- [ ] Export the list of devices that did not come back and attach it to the change ticket.

## 6. Rollback readiness

- [ ] Know the rollback target: the destination interface blocks captured before the push.
- [ ] Know who can call a rollback and the point in the window after which rollback is no longer preferred.
- [ ] If the dead-man safeguard is armed, confirm how it is disarmed once the change is verified, and confirm the recovery path it uses is reachable.
- [ ] Keep the old switches powered and cabled until the recovery sweep passes, if the physical plan allows it.

## 7. Close out

- [ ] Save the final destination configuration as a new backup version.
- [ ] Attach the change report (plan, approvals, read-back results, missing devices) to the ticket.
- [ ] Record anything that differed from the plan for the next closet.
