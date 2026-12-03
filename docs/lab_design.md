# Lab design (draft v0.1)

![Lab design](img/lab_design.png)

## Machines

| VM | OS | Role | Software |
|----|----|------|----------|
| Attacker | Kali Linux | Runs the Sliver server and listeners | Sliver (version to be recorded) |
| Victim | Ubuntu Server | Runs the Sliver implant and scripted benign traffic | Sliver implant, traffic scripts |
| Monitor | Ubuntu Server, two network cards | Routes between the two networks and records everything | tcpdump, Zeek |

The main computer (host) is used for analysis, not the VMs: feature table, model, dashboard, Git and backups.

## Networks (example addressing, to be confirmed)

| Network | Type | Range | Members |
|---------|------|-------|---------|
| A | VirtualBox Internal Network | 10.10.1.0/24 | Victim 10.10.1.10, Monitor 10.10.1.1 |
| B | VirtualBox Internal Network | 10.10.2.0/24 | Monitor 10.10.2.1, Attacker 10.10.2.10 |

The monitor forwards between A and B (IP forwarding on), so every packet between the victim and the attacker passes through it. The victim's default route is the monitor's address on A, and the attacker routes the victim's range via the monitor's address on B. Use static IP addresses.

## Rules

- Internal Networks only. Never Bridged, and no NAT with internet while an implant runs.
- Take a snapshot of every VM before installing Sliver and before each experiment run.
- Only capture files (.pcap) and Zeek logs leave the lab. Never copy the implant out.
- Shared folder on the monitor VM only. Clipboard and drag-and-drop off on the other VMs.
- Datasets and code live on the main computer (and the external SSD), never only inside a VM, because restoring a snapshot wipes what is saved there.
- Record the exact Sliver version and every scenario setting in the lab diary.

## Ways to capture the traffic

- Monitor VM as router (this design).
- VirtualBox network trace on one VM's adapter: `VBoxManage modifyvm <vm> --nictrace1 on --nictracefile1 file.pcap`. The file is written on the main computer.

## Open questions

- Which capture method is used (router or NIC trace), or both as a cross-check?
- How is benign traffic generated while the lab has no internet?
- How does DNS C2 resolve inside the isolated lab (for example, by pointing the victim's resolver at the attacker)?
- What RAM budget does each VM get, tested with all three running together?
