# Dell Endpoint Recovery: NVMe Failure Diagnosis and Workstation Restoration

A nine-day endpoint recovery project: a Dell 16 DC16251 lost its internal
NVMe SSD after a fall, and was diagnosed, preserved and restored to service
without ever writing to the failed drive.

## Incident summary

- 2026-11-17: laptop fell; the original SanDisk M.2 SSD (apparently 2230
  NVMe) was no longer detected by the firmware (BIOS storage: "None").
- Controlled substitution isolated the fault to the SSD itself: in a USB
  enclosure on a second machine it enumerated at 0B with hardware-error
  sense data, while a known-good drive read correctly in the same
  enclosure.
- One test stayed inconclusive on purpose: a known-good drive was also
  not recognized internally, but retaining-pin seating trouble during
  that test confounded the result, so the internal slot was left as an
  open question instead of a forced verdict.
- Data was restored from copies only: a hash-verified pre-incident
  backup (October 22, 3,441-file inventory) and OneDrive cloud copies.
  The failed drive was never initialized, formatted or repair-written,
  and its data remains unrecovered.
- 2026-11-26: a replacement ADATA 512 GB NVMe SSD was installed
  internally and validated. Windows 11 Home runs from Disk 0 over NVMe,
  storage reports Healthy and Online, Wi-Fi links at 1.2 Gbps, and a
  direct Tailscale ping to a Raspberry Pi node answers in 10 ms.

![SanDisk SSD label with identifiers covered](images/sandisk-label-v2.jpg)

*The failed drive: the original SanDisk 1 TB NVMe, retained under a no-write rule, identifiers covered. The label identifies the drive; the fault isolation is documented in the text and diagrams.*

## Method

1. Localize the symptom at firmware level before involving an OS.
2. Test the suspect drive on a known-good path (enclosure + second host).
3. Clear the test equipment with a known-good drive in the same path.
4. Test the machine with a known-good drive; log confounds, do not
   bury them.
5. Keep failed media read-only from the first minute.
6. Restore in reversible stages: external operation first, internal
   installation second, fallback preserved until the internal boot is
   proven.
7. Label every claim: verified, reported, recollection or hypothesis.
   No root cause is claimed in this project, because none was proven.

## Continuity during the outage

A Raspberry Pi carried the roles that could move: standby DNS (Pi-hole),
backup storage, and an interim development host for the recovery of the
development environment the laptop had held. Primary work ran from a
phone for nine days.

![OneDrive mobile showing the AI-Workspace folder](images/workspace-mobile.jpg)

*The workspace from the phone during the outage: OneDrive mobile, files reachable.*

## Results and open items

Restored and validated: internal NVMe boot, storage health, Wi-Fi,
Tailscale connectivity. Validated in the closure checks that followed:
Bluetooth pairing and audio with Sony headphones, a clean restart with
normal sign-in, and a read-only diagnostic re-check of the failed
SanDisk, which still did not enumerate and was not written to. Still
open: root cause (inconclusive by design) and a backup of the new
installation. The full closure document records the evidence, the
limitations and the lessons in detail.

![Get-Disk output showing Disk 0 ADATA NVMe Online and a USB flash disk](images/get-disk.png)

*Get-Disk after the restore: Disk 0 is the internal ADATA NVMe, Online. The only other enumerated disk is a USB flash drive.*

![Add a device dialog: Couldn't connect, Bluetooth off](images/bluetooth-off.png)

*First Bluetooth check, 3:48 PM: pairing failed while Bluetooth was turned off.*

![Add a device dialog: WH-CH530 series connected, mic and audio](images/bluetooth-paired.png)

*Second check, 3:53 PM: WH-CH530 series connected, mic and audio. Playback through the headphones was verified separately in the closure checks.*

![OneDrive back up folders dialog](images/onedrive-folder-backup.jpg)

*OneDrive folder backup on the restored machine: Desktop, Documents and Pictures backed up. Music and Videos sit outside folder backup.*

![OneDrive web file list showing the sync test file](images/onedrive-sync-test-v2.jpg)

*Live sync test, November 26, 2026: a 26-byte test file created on the Dell at 7:05 PM ET appeared in OneDrive web about a minute later, according to the verification note. This confirms one successful upload, not synchronization of every existing file.*

Six items in Documents, Project4 displayed OneDrive synchronization
error badges on November 26, 2026. The per-file cause was not diagnosed,
and their current synchronization state remains unverified. A separate
test confirmed one successful upload to OneDrive.

![File History settings showing File History turned off](images/file-history-off-v2.jpg)

*File History was disabled at closure. System Protection was also disabled, and an image backup of the new installation remained outstanding, as documented in the closure checks.*

## Lessons

- A verified backup made before the incident is the recovery.
- Sync is not backup; keep both, labeled as what they are.
- One confounded test, honestly logged, is worth more than a forced
  diagnosis.

## Diagrams

### Fault-isolation test topology (2026-11-17)

```mermaid
flowchart TD
    A[Dell 16 DC16251<br/>BIOS storage: None] --> B{Test 1: suspect SanDisk<br/>in USB enclosure on Proxmox host}
    B -->|USB bridge enumerated<br/>capacity 0B, hardware-error sense data| C[SanDisk not reading<br/>on a known-good path]
    D[Test 2: different SSD<br/>same enclosure, same host] -->|reads at correct size| E[Enclosure, cable and host cleared]
    A --> F{Test 3: known-good SSD<br/>installed internally}
    F -->|not recognized| G[Inconclusive:<br/>retaining-pin seating confound logged]
    A --> H{Test 4: older SSD}
    H -->|reaches BitLocker recovery screen| I[Machine can carry a drive to<br/>Windows boot recovery]
    C --> J[Working conclusion:<br/>fault isolated to the SanDisk,<br/>root cause not claimed]
    E --> J
    G --> J
    I --> J
```

### Workstation continuity during the outage (2026-11-17 to 2026-11-26)

```mermaid
flowchart LR
    U[Brandon<br/>iPhone 15 Pro] -->|daily work, approvals| PI
    PI[Raspberry Pi] --> DNS[Pi-hole standby DNS<br/>verified healthy 2026-11-21]
    PI --> BK[Backup storage<br/>VM backups over NFS]
    PI --> DEV[Interim dev host<br/>Codex remote execution,<br/>MCP recovery, Project Mode v2.1 build]
    HOST[Proxmox host<br/>likely offline after ISP switch] -.->|primary DNS VM down| DNS
    DELL[Dell 16 DC16251<br/>out of service] -.->|roles moved| PI
```

### Restored end state (2026-11-26)

```mermaid
flowchart LR
    DELL[Dell 16 DC16251] --> SSD[ADATA SM2P41C3 512 GB<br/>internal NVMe, Disk 0<br/>Healthy and Online]
    DELL --> WIN[Windows 11 Home<br/>C: on Partition 3]
    DELL -->|Wi-Fi, 1.2 Gbps link| NET[Home network]
    DELL -->|Tailscale direct ping, 10 ms| PI[Raspberry Pi<br/>DNS standby, backups, dev host]
    DELL -->|files restored 2026-11-25| OD[OneDrive cloud copies]
    BAK[Desktop-Backup-2026-10-22<br/>hash-verified inventory] -->|October base recovered| DELL
    OLD[Original SanDisk SSD<br/>retained, no-write rule] -.->|data unrecovered,<br/>thread closed by owner| X[Not accessed]
```
