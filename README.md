# Proxmox VE 9 on Amazon EC2

English | [한국어](README.ko.md)

A single cloud-init file that turns a stock Debian 13 EC2 instance into a working
Proxmox VE 9 host, with a NAT network for guests managed through Proxmox SDN.

No custom AMI, no ISO upload. Launch the instance with the user data and wait about
five minutes.

## What you get

- Proxmox VE 9 installed on Debian 13 (trixie), booted into the Proxmox kernel
- KVM guests through EC2 nested virtualization (or bare metal)
- Guest network `vnat0` (`10.100.200.0/24`) with SNAT and DHCP, editable in
  **Datacenter > SDN**
- Amazon Time Sync as the preferred NTP source
- Subscription-only repository disabled, `pve-no-subscription` enabled
- Install milestones and errors in the system journal and on the serial console

```
 Internet
    |
 [ VPC subnet ]  enp39s0 = instance private IP (managed by netplan/networkd)
    |
 [ EC2: Proxmox VE ]
    |   SNAT 10.100.200.0/24 -> instance IP
 [ vnat0 10.100.200.1/24 ]  dnsmasq DHCP .100-.200, DNS 169.254.169.253
    |
  VM / CT  10.100.200.x
```

## Tested with

| Item | Value |
|---|---|
| Date | 2026-12-03 |
| Region | ap-northeast-2 |
| Instance type | m7i.xlarge (nested virtualization) |
| AMI | Debian 13 official, `debian-13-amd64-20261130-2678` |
| Boot mode | legacy-bios (AMI default) |
| Result | pve-manager 9.3.1, kernel 7.0.14-31-pve |

## Requirements

- **Instance type** with hardware virtualization:
  - Nested virtualization: C7i, M7i, R7i, C8i, M8i, R8i, I7i, X8i families and their
    flex variants. Check your Region with
    `aws ec2 describe-instance-types --filters Name=processor-info.supported-features,Values=nested-virtualization`.
  - Bare metal (`*.metal*`) also works and is recommended by AWS for
    performance-sensitive workloads.
- **AMI**: official Debian 13 amd64 (`/aws/service/debian/release/13/latest/amd64`).
- **Root volume**: 100 GiB or more. VM disks live on the `local` storage
  (`/var/lib/vz`) on the root file system.
- **IMDSv2 with hop limit 1**, so guests behind NAT cannot read instance metadata or
  role credentials.
- **Security group**: SSH (22) from your IP. Optionally 8006 from your IP for the
  web UI.

## Quick start

```bash
aws ec2 run-instances --region ap-northeast-2 \
  --image-id resolve:ssm:/aws/service/debian/release/13/latest/amd64 \
  --instance-type m7i.xlarge \
  --cpu-options NestedVirtualization=enabled \
  --key-name <key-pair> --subnet-id <subnet-id> --security-group-ids <sg-id> \
  --metadata-options HttpTokens=required,HttpPutResponseHopLimit=1,HttpEndpoint=enabled \
  --block-device-mappings 'DeviceName=/dev/xvda,Ebs={VolumeSize=200,VolumeType=gp3}' \
  --user-data file://pve-cloud-init.yaml \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=proxmox}]'
```

`DeviceName` must match the AMI root device (`/dev/xvda`), otherwise the size applies
to an extra volume instead of the root disk.

Follow progress without logging in:

```bash
aws ec2 get-console-output --region ap-northeast-2 --instance-id <id> --latest \
  --output text | grep 'pve-install:'
```

A successful run ends with:

```
pve-install: [summary] pve-manager/9.x.x/... kernel=7.x.x-pve
pve-install: [summary] vnat0=10.100.200.1/24 snat=ok dhcp=active
pve-install: install complete
```

## Access the web UI

1. SSH in as `admin` and set a root password for the web UI: `sudo passwd root`
2. Open a tunnel: `ssh -L 8006:localhost:8006 admin@<public-ip>`
3. Browse to <https://localhost:8006> and log in as `root`, realm **Linux PAM**.

Opening 8006 in the security group works too. Restrict it to your IP and enable
TOTP for root (**Datacenter > Permissions > Two Factor**).

## Create a guest

Choose bridge `vnat0` and leave IPv4 on DHCP. The guest gets an address from
`10.100.200.100` to `10.100.200.200`, gateway `10.100.200.1` and DNS
`169.254.169.253`.

Guests can reach the internet. Inbound connections to guests are not set up; add
DNAT/port forwarding rules on the host if you need them.

## How it works

The script is installed as a cloud-init per-boot script, so it runs on every boot and
picks the next step from the current state.

| Boot | Step |
|---|---|
| 1 (Debian kernel) | Set the grub-pc install device, add the Proxmox repository and key (SHA-256 checked), `full-upgrade`, install `proxmox-default-kernel`, verify `dpkg --audit` is clean, reboot |
| 2 (Proxmox kernel) | Install `proxmox-ve`, disable the subscription repository, remove Debian kernels, configure chrony, create the SDN zone/vnet/subnet, apply it, verify `vnat0` and the SNAT rule, write `/var/lib/pve-install.done` |
| 3+ | Refresh `/etc/hosts` with the current private IP and check that `vnat0` is up |

Any failing command stops the script and writes `FAIL` plus the last 30 log lines to
the journal and the serial console. Rebooting retries from the last incomplete step.

## Logs

| What | Command |
|---|---|
| Milestones, warnings, failures (all boots) | `journalctl -t pve-install` |
| Warnings and failures only | `journalctl -t pve-install -p warning` |
| Full output (apt, command trace) | `/var/log/pve-install.log` |
| cloud-init | `cloud-init status --long`, `/var/log/cloud-init.log` |
| Without logging in | `aws ec2 get-console-output ... \| grep pve-install:` |

## Debugging with the EC2 serial console

If the network breaks you need a password to log in on the serial console. Add this
to the user data for test runs only, and remove it before sharing the file:

```yaml
chpasswd:
  expire: false
  users:
    - name: admin
      password: "<output of: openssl passwd -6>"
      type: hash
```

Enable serial console access once per Region with
`aws ec2 enable-serial-console-access`. User data is readable through IMDS and by
anyone with `ec2:DescribeInstanceAttribute`, so lock the account after debugging:
`sudo passwd -l admin`.

## Limitations

- **Cloning the instance**: the SNAT rule contains the private IP at install time.
  On a clone, click **Datacenter > SDN > Apply** once.
- Nested virtualization is slower than bare metal. Use a `*.metal*` instance for
  performance-sensitive guests.

## Customizing

- **Guest subnet**: replace `10.100.200` in `pve-cloud-init.yaml`.
- **Hostname**: change `hostname`, `fqdn` and `pve.lab.internal` in the script.
- **Mail**: postfix is set to *Local only*. Configure a relay or a notification
  target in **Datacenter > Notifications** if you want alerts.

## References

- [Use nested virtualization to run hypervisors in Amazon EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-ec2-nested-virtualization.html)
- [Install Proxmox VE on Debian 13 Trixie](https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_13_Trixie)
- [Proxmox VE Software-Defined Network](https://pve.proxmox.com/pve-docs/chapter-pvesdn.html)
- [systemd-ssh-generator(8)](https://man7.org/linux/man-pages/man8/systemd-ssh-generator.8.html)
