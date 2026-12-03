# Amazon EC2에서 Proxmox VE 9 실행하기

[English](README.md) | 한국어

cloud-init 파일 하나로 일반 Debian 13 EC2 인스턴스를 Proxmox VE 9 호스트로 만듭니다.
게스트용 NAT 네트워크는 Proxmox SDN으로 구성되어 웹 UI에서 관리할 수 있습니다.

별도 AMI를 만들거나 ISO를 올릴 필요가 없습니다. user data를 넣고 인스턴스를 띄운 뒤
5분 정도 기다리면 됩니다.

## 구성 결과

- Debian 13(trixie) 위에 Proxmox VE 9 설치, Proxmox 커널로 부팅
- EC2 중첩 가상화(또는 베어메탈)로 KVM 게스트 실행
- 게스트 네트워크 `vnat0`(`10.100.200.0/24`): SNAT와 DHCP 포함,
  **Datacenter > SDN**에서 수정 가능
- Amazon Time Sync를 우선 시간 소스로 사용
- 구독 전용 저장소 비활성화, `pve-no-subscription` 저장소 사용
- 설치 단계와 오류를 시스템 저널과 시리얼 콘솔에 기록

```
 인터넷
    |
 [ VPC 서브넷 ]  enp39s0 = 인스턴스 사설 IP (netplan/networkd가 관리)
    |
 [ EC2: Proxmox VE ]
    |   SNAT 10.100.200.0/24 -> 인스턴스 IP
 [ vnat0 10.100.200.1/24 ]  dnsmasq DHCP .100-.200, DNS 169.254.169.253
    |
  VM / CT  10.100.200.x
```

## 테스트 환경

| 항목 | 값 |
|---|---|
| 날짜 | 2026-12-03 |
| 리전 | ap-northeast-2 |
| 인스턴스 타입 | m7i.xlarge (중첩 가상화) |
| AMI | Debian 13 공식, `debian-13-amd64-20261130-2678` |
| 부팅 모드 | legacy-bios (AMI 기본값) |
| 결과 | pve-manager 9.3.1, 커널 7.0.14-31-pve |

## 요구 사항

- **하드웨어 가상화를 지원하는 인스턴스 타입**
  - 중첩 가상화: C7i, M7i, R7i, C8i, M8i, R8i, I7i, X8i 계열과 flex 변형.
    리전별 지원 여부는
    `aws ec2 describe-instance-types --filters Name=processor-info.supported-features,Values=nested-virtualization`
    로 확인합니다.
  - 베어메탈(`*.metal*`)도 동작합니다. 성능이 중요한 워크로드에는 AWS도 베어메탈을
    권장합니다.
- **AMI**: Debian 13 amd64 공식 이미지(`/aws/service/debian/release/13/latest/amd64`)
- **루트 볼륨**: 100 GiB 이상. VM 디스크는 루트 파일 시스템의 `local` 스토리지
  (`/var/lib/vz`)에 저장됩니다.
- **IMDSv2, hop limit 1**: NAT 뒤의 게스트가 인스턴스 메타데이터나 IAM 역할 자격 증명을
  읽지 못하게 합니다.
- **보안 그룹**: 내 IP에서 SSH(22). 웹 UI를 직접 열려면 내 IP에서 8006.

## 빠른 시작

```bash
aws ec2 run-instances --region ap-northeast-2 \
  --image-id resolve:ssm:/aws/service/debian/release/13/latest/amd64 \
  --instance-type m7i.xlarge \
  --cpu-options NestedVirtualization=enabled \
  --key-name <키페어> --subnet-id <서브넷ID> --security-group-ids <보안그룹ID> \
  --metadata-options HttpTokens=required,HttpPutResponseHopLimit=1,HttpEndpoint=enabled \
  --block-device-mappings 'DeviceName=/dev/xvda,Ebs={VolumeSize=200,VolumeType=gp3}' \
  --user-data file://pve-cloud-init.yaml \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=proxmox}]'
```

`DeviceName`은 AMI의 루트 디바이스(`/dev/xvda`)와 같아야 합니다. 다르면 루트 디스크는
그대로이고 지정한 크기의 볼륨이 하나 더 붙습니다.

로그인하지 않고 진행 상황 보기:

```bash
aws ec2 get-console-output --region ap-northeast-2 --instance-id <ID> --latest \
  --output text | grep 'pve-install:'
```

정상이면 마지막에 아래 줄이 찍힙니다.

```
pve-install: [summary] pve-manager/9.x.x/... kernel=7.x.x-pve
pve-install: [summary] vnat0=10.100.200.1/24 snat=ok dhcp=active
pve-install: install complete
```

## 웹 UI 접속

1. `admin`으로 SSH 접속 후 웹 UI용 root 비밀번호 설정: `sudo passwd root`
2. 터널 열기: `ssh -L 8006:localhost:8006 admin@<퍼블릭IP>`
3. <https://localhost:8006> 접속, 사용자 `root`, 영역(Realm) **Linux PAM**

보안 그룹에서 8006을 열어도 접속됩니다. 이때는 소스를 내 IP로 제한하고 root 계정에
TOTP를 켜세요(**Datacenter > Permissions > Two Factor**).

## 게스트 만들기

브리지는 `vnat0`, IPv4는 DHCP로 둡니다. 게스트는 `10.100.200.100`~`10.100.200.200`
범위의 주소를 받고, 게이트웨이 `10.100.200.1`, DNS `169.254.169.253`을 씁니다.

게스트에서 인터넷으로 나가는 통신은 됩니다. 밖에서 게스트로 들어오는 통신은 설정되어
있지 않으니, 필요하면 호스트에 DNAT(포트 포워딩) 규칙을 추가하세요.

## 동작 방식

스크립트는 cloud-init per-boot 스크립트로 설치됩니다. 매 부팅마다 실행되며 현재 상태를
보고 다음 단계를 고릅니다.

| 부팅 | 하는 일 |
|---|---|
| 1 (Debian 커널) | grub-pc 설치 디스크 지정, Proxmox 저장소와 키 추가(SHA-256 검증), `full-upgrade`, `proxmox-default-kernel` 설치, `dpkg --audit` 확인 후 재부팅 |
| 2 (Proxmox 커널) | `proxmox-ve` 설치, 구독 저장소 비활성화, Debian 커널 제거, chrony 설정, SDN zone/vnet/subnet 생성과 적용, `vnat0`과 SNAT 규칙 검증, `/var/lib/pve-install.done` 생성 |
| 3 이후 | `/etc/hosts`를 현재 사설 IP로 갱신하고 `vnat0` 상태 점검 |

명령이 하나라도 실패하면 스크립트가 멈추고, `FAIL`과 로그 마지막 30줄을 저널과 시리얼
콘솔에 남깁니다. 재부팅하면 끝나지 않은 단계부터 다시 시도합니다.

## 로그

| 무엇을 | 명령 |
|---|---|
| 단계, 경고, 실패 (모든 부팅) | `journalctl -t pve-install` |
| 경고와 실패만 | `journalctl -t pve-install -p warning` |
| 전체 출력 (apt 출력, 명령 추적) | `/var/log/pve-install.log` |
| cloud-init | `cloud-init status --long`, `/var/log/cloud-init.log` |
| 로그인 없이 | `aws ec2 get-console-output ... \| grep pve-install:` |

## EC2 시리얼 콘솔로 디버깅하기

네트워크가 끊기면 시리얼 콘솔로 로그인해야 하고, 그러려면 비밀번호가 필요합니다.
테스트할 때만 아래 내용을 user data에 추가하고, 파일을 공유하기 전에는 반드시 지우세요.

```yaml
chpasswd:
  expire: false
  users:
    - name: admin
      password: "<openssl passwd -6 출력값>"
      type: hash
```

시리얼 콘솔 접근은 리전마다 한 번 `aws ec2 enable-serial-console-access`로 켭니다.
user data는 IMDS와 `ec2:DescribeInstanceAttribute` 권한으로 누구나 읽을 수 있으므로,
디버깅이 끝나면 `sudo passwd -l admin`으로 계정을 잠그세요.

## 제약 사항

- **인스턴스 복제**: SNAT 규칙에는 설치 당시의 사설 IP가 들어 있습니다. 복제한
  인스턴스에서는 **Datacenter > SDN > Apply**를 한 번 누르세요.
- 중첩 가상화는 베어메탈보다 느립니다. 성능이 중요한 게스트는 `*.metal*` 인스턴스를
  쓰세요.

## 바꿔 쓰기

- **게스트 서브넷**: `pve-cloud-init.yaml`의 `10.100.200`을 바꿉니다.
- **호스트 이름**: `hostname`, `fqdn`과 스크립트 안의 `pve.lab.internal`을 바꿉니다.
- **메일**: postfix는 *Local only*로 설정되어 있습니다. 알림을 받으려면
  **Datacenter > Notifications**에서 릴레이나 알림 대상을 설정하세요.

## 참고 문서

- [Use nested virtualization to run hypervisors in Amazon EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-ec2-nested-virtualization.html)
- [Install Proxmox VE on Debian 13 Trixie](https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_13_Trixie)
- [Proxmox VE Software-Defined Network](https://pve.proxmox.com/pve-docs/chapter-pvesdn.html)
- [systemd-ssh-generator(8)](https://man7.org/linux/man-pages/man8/systemd-ssh-generator.8.html)
