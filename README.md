# Project: Secure Linux Storage Provisioning
**Institution:** Jedha Cybersecurity Course
**System User:** Pereyra Damian
**Company Context:** RoboYak Industries (Autonomous Mountain Herding Robots)

## 1. Project Objective
The goal was to provision a secure, encrypted storage partition on `/dev/sdb` to protect sensitive design schematics and AI training datasets. The implementation follows strict company policies regarding data-at-rest encryption and malware prevention.

## 2. Technical Requirements
- [x] Encryption at rest (LUKS)
- [x] Formatted with **ext4**
- [x] Secure mount options (`noexec`, `nosuid`, `nodev`)
- [x] Persistent mounting on system boot

## 3. Key Concepts
* **LUKS (Linux Unified Key Setup):** It is the standard for Linux hard disk encryption. It ensures that data is protected at rest, requiring a passphrase to map the encrypted device into a usable volume.

## 4. Implementation Steps

### Partition Encryption
The storage device `/dev/sdb` was initialized with LUKS for full-disk encryption:
```bash
sudo cryptsetup luksFormat /dev/sdb

Volume Mapping and Formatting
The encrypted container was opened as secure_data and formatted with the ext4 filesystem:

Bash
sudo cryptsetup open /dev/sdb secure_data
sudo mkfs.ext4 /dev/mapper/secure_data

Secure Mount Configuration
A dedicated mount point was created at /mnt/secure_storage. The volume was mounted using restrictive flags to prevent the execution of binaries and protect system integrity:

Bash
sudo mkdir -p /mnt/secure_storage
sudo mount -o noexec,nosuid,nodev /dev/mapper/secure_data /mnt/secure_storage

4. Automation & Persistence
To ensure the partition mounts automatically upon reboot, the following system files were updated:

File: /etc/crypttab Maps the UUID of the physical device to the virtual device name: secure_data UUID=38f7dc95-6aff-42be-be75-aa99c8233de3 none luks

File: /etc/fstab Defines the mount parameters for the decrypted mapper device: /dev/mapper/secure_data /mnt/secure_storage ext4 defaults,noexec,nodev,nosuid 0 2

5. Final Verification
The configuration was verified using lsblk and mount | grep secure_storage, confirming that:

The device is correctly mapped as a cryptographic volume.

The noexec flag is active, preventing accidental malware execution from the data directory.

The system configuration files are valid (sudo mount -a executed without errors).



