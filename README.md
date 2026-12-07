# Codyssey | AWS 클라우드 인프라 구축 실습

> 실습일: 2026-12-07 · 필수 과제 중심 · 보너스 미수행  
> 제출 및 구술 평가 대비 통합본 — 실제 콘솔 화면 및 터미널 로그 기반

## 1. 실습 개요와 결과

VPC를 직접 생성하고 Public Subnet, Internet Gateway(IGW), Route Table, Security Group을 구성하였다. EC2에 SSH로 접속하여 Nginx를 설치하고 내부 및 외부 HTTP 접속을 검증하였다. 구축 중 발생한 VPC 선택 오류와 Windows의 PEM 파일 권한 오류를 분석하고 해결하였다.

**외부 접속 검증 방식: A (브라우저)**  
**실습 당시 URL:** `http://54.252.208.67`  
**검증 결과:** 외부 Chrome 브라우저에서 `Welcome to nginx!` 페이지 표시 성공. EC2 내부 `curl -I http://localhost` 결과 `HTTP/1.1 200 OK` 확인. 리소스 정리 이후에는 이 URL이 더 이상 유효하지 않을 수 있다.

![외부 접속 성공 화면](screenshots/13-final-nginx.png)

*그림 1. 실제 외부 접속 증빙. 주소창의 '주의 요함'은 HTTP 사용에 따른 표시이며 과제의 A 방식에 부합한다. 원본 스크린샷의 개인정보성 UI는 가림 처리하였다.*

### 진행 상태

| 항목 | 결과 / 근거 |
|---|---|
| VPC, Subnet 생성 | 확인 — 최종 EC2의 VPC 및 Subnet 정보 |
| IGW 연결 | 확인 — Attached 화면 |
| Route Table 설정 | 확인 — `0.0.0.0/0 → IGW` 활성, 명시적 서브넷 연결 1개 (그림 §3-2) |
| Security Group | 확인 — EC2에 codyssey-web-sg 연결, TCP 22 특정 공인 IP/32, TCP 80 전체 IPv4 허용 |
| EC2 생성 및 SSH | 성공 — Ubuntu 로그인 로그 |
| 아웃바운드 인터넷 통신 | 성공 — example.com HTTP/2 200 |
| Nginx 설치 및 내부 검증 | 성공 — active (running), HTTP/1.1 200 OK |
| 외부 접속 | 성공 — 브라우저 스크린샷 |
| IAM 최소권한 | 역할 목록 확인 — AccountFullAccessRole 존재 및 사용 정황; 실제 연결 정책과 최소권한은 미확인 |
| 트러블슈팅 | 2건 기록 (아래 §5), 리전 제한 별도 기록 |
| 리소스 정리 | 미수행/미확인 — §7 진행 필요 |
| 보너스 HTTPS/Docker | 미수행 (선택 과제) |

**제약 사항:** 과제는 서울 리전(ap-northeast-2)을 요구하지만, 실습 계정은 시드니 리전(ap-southeast-2)에 프로젝트가 할당되어 서울 접근을 차단한다. 따라서 현재 결과는 시드니에서 검증한 것이다. 담당자에게 예외 인정 여부를 확인해야 한다. 또한 IAM 최소권한 및 리소스 삭제는 아직 확인되지 않았으므로 완료로 기재하지 않았다.

## 2. 아키텍처 및 개발 환경

![AWS 아키텍처](docs/architecture.png)

*그림 2. 실습 기록 기반으로 재작성한 구성도. 라우팅 및 SG 세부 규칙은 추가 콘솔 캡처로 확인하였다.*

| 구분 | 실습 정보 |
|---|---|
| Region | ap-southeast-2 (시드니) |
| VPC ID | `vpc-04154fd66a328c8fc` |
| VPC CIDR | `10.0.0.0/16` (최종 local 경로 확인) |
| Public Subnet | `codyssey-public-subnet` |
| Subnet ID | `subnet-0e7b18a539d30d001` |
| Subnet CIDR | `10.0.1.0/24` |
| Internet Gateway | `igw-0f00f27ee87899a00` |
| Route Table ID | `rtb-02533498167acf3fd` |
| Route Table 확인 경로 | `0.0.0.0/0 → IGW` |
| Security Group | `sg-0fb8c8aafc81518c8` (codyssey-web-sg), HTTP 80 전체 IPv4, SSH 22 특정 공인 IP/32 |
| EC2 이름 | `codyssey-web-server` |
| EC2 ID | `i-00d9add0db757ae7c` |
| 인스턴스 유형 | `t3.micro` |
| OS | Ubuntu 26.04.1 LTS (로그 기준) |
| EBS | 8GiB gp3로 설정하도록 안내; 실제 콘솔 스토리지 탭 확인 필요 |
| Public IPv4 | `54.252.208.67` (실습 당시) |
| Private IPv4 | `10.0.1.52` |
| 웹 서버 | Nginx 1.28.3 |
| 접속 도구 | Windows PowerShell SSH / VS Code Remote-SSH 사용 준비 |
| 키 페어 | 기존 RSA PEM 재사용 (파일 내용 미포함) |

### 네트워크 동작 원리

외부 클라이언트는 EC2의 퍼블릭 IPv4 주소로 요청한다. IGW가 VPC와 인터넷의 연결을 제공하고, EC2의 퍼블릭 IPv4와 프라이빗 IPv4 간 주소 변환을 처리한다. Public Subnet의 Route Table은 VPC 내부 목적지는 local로, 더 구체적인 경로와 일치하지 않는 IPv4 목적지는 IGW로 보내도록 한다. Security Group과 Network ACL의 허용 조건을 만족한 요청은 EC2의 Nginx에 전달되며 응답은 반대 방향으로 반환된다. Route Table은 패킷이 통과하는 별도 서버가 아니라 네트워크 경로를 결정하는 규칙이다.

### 최종 보안 설정

| 방향 | 유형 | 프로토콜/포트 | 소스/목적지 | 이유 |
|---|---|---|---|---|
| Inbound | HTTP | TCP 80 | `0.0.0.0/0` | 공개 웹 서비스 |
| Inbound | SSH | TCP 22 | 관리자 공인 IP/32 | 원격 관리만 허용 |
| Inbound | 기타 | - | 허용 규칙 없음 | 불필요한 포트 차단 |
| Outbound | 모든 트래픽 | 기본 규칙 | `0.0.0.0/0` | 설치 및 외부 연결 테스트 |

위 표는 최종 EC2 보안 탭에서 확인한 실제 규칙이다. SSH는 단일 공인 IPv4(/32)로 제한되어 있으며 HTTP와 SSH 두 인바운드 규칙만 표시된다. Security Group은 상태 저장 방식(stateful)이므로 허용된 연결의 응답 트래픽을 별도의 반대 방향 규칙 없이 허용한다.

## 3. 구축 과정 및 화면 증빙

### 3-1. VPC, Public Subnet, Internet Gateway

사용자 정의 VPC에 `10.0.1.0/24` 서브넷을 만들고, Internet Gateway를 연결하였다. 아래 화면에서 IGW 상태가 `Attached`로 나타난다.

![IGW 연결 완료](screenshots/01-igw-attached.png)

### 3-2. Route Table 생성 및 서브넷 연결

라우팅 테이블 생성 시 기본 VPC 대신 직접 만든 VPC를 선택했다. 다음 화면은 실제 선택 단계와 서브넷 연결 **이전** 상태를 기록한 것이다. 이후 SSH, 외부 웹 접속, 인터넷 아웃바운드가 성공했다. 추가 캡처에서 `0.0.0.0/0 → igw-0f00f27ee87899a00`, `10.0.0.0/16 → local` 두 경로가 모두 활성 상태이고, 실습용 서브넷이 명시적으로 연결되어 있음을 확인하였다.

![라우팅 테이블 VPC 선택 화면](screenshots/02-route-vpc-selection.png)

![명시적 연결 이전 화면](screenshots/03-subnet-before-association.png)

![최종 서브넷 연결](screenshots/11-final-subnet.png)

*명시적 연결 1개, 연결되지 않은 서브넷 0개.*

![최종 라우팅 테이블](screenshots/12-final-routes.png)

*기본 인터넷 경로와 local 경로 모두 활성.*

### 3-3. Security Group 및 리전 제한

서울 리전 접근이 제한되었으므로 할당된 시드니 리전으로 복귀하였다. 아래는 제한 안내 화면과 초기 보안 그룹 목록이다. 초기 목록은 사용자 정의 보안 그룹 생성 완료를 증명하는 화면은 아니다.

![서울 리전 제한](screenshots/04-region-restriction.png)

![시드니 초기 보안 그룹 목록](screenshots/05-security-groups.png)

![최종 EC2 보안 그룹과 인바운드 규칙](screenshots/10-final-security.png)

*최종 인스턴스에 codyssey-web-sg가 연결되어 있고 TCP 22는 특정 공인 IP/32, TCP 80은 모든 IPv4에 허용된다. 아웃바운드는 전체 허용이다. 계정 번호 및 접속자 IP 일부는 가림 처리.*

### 3-4. EC2 최종 생성

기본 VPC에 잘못 생성했던 인스턴스를 대신하여 사용자 정의 VPC에 새 인스턴스를 생성하였다. 최종 인스턴스의 프라이빗 IP가 `10.0.1.52`이고, 올바른 VPC 및 Subnet이 표시된다. 퍼블릭 IP가 자동 할당되어 외부 SSH와 HTTP 접속이 가능해졌다.

![최종 EC2 정보](screenshots/08-correct-ec2.png)

### 3-5. SSH 접속 설정 (Windows)

PowerShell에서 SSH 설정 파일을 열어 접속 별칭을 등록하였다.

```powershell
notepad "$HOME\.ssh\config"
```

```ssh-config
Host codyssey-aws
    HostName 54.252.208.67
    User ubuntu
    IdentityFile ~/Downloads/codyssey-key.pem
    IdentitiesOnly yes
```

```powershell
ssh codyssey-aws
```

호스트 키의 신뢰 여부를 묻는 최초 접속 메시지에 응답하고, 이후 PEM 파일의 접근 권한 문제를 해결하여 접속했다. 호스트 지문은 AWS 시스템 로그와 대조하는 것이 바람직하나 이번 실습에서 독립적으로 대조했는지는 확인되지 않았다. VS Code Remote-SSH는 위 별칭으로 접속할 수 있으며, 원격 OS는 Linux로 선택한다. 최종 성공 증빙은 PowerShell SSH 로그이며 VS Code 자체 접속 성공 화면은 별도로 제공되지 않았다.

## 4. 웹 서버 설치 및 실제 로그

아래는 사용자가 제공한 터미널 출력에서 핵심 부분을 발췌한 것이다. 장문의 패키지 다운로드 목록 등은 생략하였고 개인 PC 식별 정보는 가렸다. 예시로 꾸며낸 실행 결과는 포함하지 않았다. 시간은 원본 UTC 기준이다 (한국 시각은 UTC+9).

### 4-1. SSH 로그인 성공

```text
PS> ssh codyssey-aws
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-1021-aws x86_64)

System information as of Mon Dec  7 13:14:05 UTC 2026
Memory usage: 25%
IPv4 address for ens5: 10.0.1.52

ubuntu@ip-10-0-1-52:~$
```

### 4-2. 아웃바운드 인터넷 통신

```text
ubuntu@ip-10-0-1-52:~$ curl -I https://example.com
HTTP/2 200
date: Mon, 07 Dec 2026 13:15:36 GMT
content-type: text/html; charset=utf-8
server: cloudflare
cf-cache-status: HIT
```

HTTP 200 응답은 EC2에서 외부 인터넷으로 요청을 보내고 응답을 수신하는 통신이 가능하다는 근거이다. `-I`는 HTTP HEAD 요청으로 응답 헤더를 확인하는 옵션이다.

### 4-3. Nginx 설치

```text
ubuntu@ip-10-0-1-52:~$ sudo apt update
Fetched 31.8 MB in 5s (6850 kB/s)
3 packages can be upgraded. Run 'apt list --upgradable' to see them.

ubuntu@ip-10-0-1-52:~$ sudo apt install nginx -y
Installing:
  nginx
Installing dependencies:
  nginx-common
Summary:
  Upgrading: 0, Installing: 2, Removing: 0, Not Upgrading: 3
Download size: 669 kB
Space needed: 1882 kB / 4013 MB available
Setting up nginx-common (1.28.3-2ubuntu1.14) ...
Setting up nginx (1.28.3-2ubuntu1.14) ...
 * Upgrading binary nginx [ OK ]
No services need to be restarted.
```

설치 중 `debconf: unable to initialize frontend: Dialog` 경고는 터미널 크기 때문에 발생하였고 Readline으로 대체되어 설치가 정상 완료되었다.

### 4-4. 서비스 실행 및 자동 시작 설정

```text
ubuntu@ip-10-0-1-52:~$ sudo systemctl enable --now nginx
Synchronizing state of nginx.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable nginx

ubuntu@ip-10-0-1-52:~$ sudo systemctl status nginx --no-pager
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-12-07 13:16:14 UTC; 23s ago
   Main PID: 2577 (nginx)
      Tasks: 3 (limit: 627)
     Memory: 3.1M (peak: 13.9M)
        CPU: 54ms
```

`enable --now`는 서비스 즉시 실행과 재부팅 시 자동 시작을 함께 설정한다.

### 4-5. 내부 HTTP 검증

```text
ubuntu@ip-10-0-1-52:~$ curl -I http://localhost
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Mon, 07 Dec 2026 13:16:42 GMT
Content-Type: text/html
Content-Length: 615
Last-Modified: Mon, 07 Dec 2026 13:16:13 GMT
Connection: keep-alive
ETag: "6b16b19d-267"
Accept-Ranges: bytes
```

내부 HTTP 응답 200을 확인하였으며 이후 외부 브라우저에서 페이지 정상 표시까지 확인하였다(그림 1). 평가 시 GET 요청을 추가로 확인하려면 `curl -s -o /dev/null -w '%{http_code}\n' http://localhost`를 실행하면 된다. 이 추가 명령은 아직 실행한 기록이 없다.

## 5. 트러블슈팅 보고서

### 장애 1 — 잘못된 VPC에 EC2 생성 및 SSH 연결 실패

| 단계 | 실제 수행 내용 |
|---|---|
| 증상 | VS Code Remote-SSH 연결 실패. PowerShell의 TCP 22 테스트 결과 False. EC2 생성 시 기존 사용자 정의 SG가 선택 목록에 나타나지 않음. |
| 가설 | EC2가 실습용 VPC가 아닌 기본 VPC에 생성되어 기존 실습용 SG를 선택하지 못했을 가능성. |
| 검증 | EC2 네트워킹 탭에서 실제 VPC ID `vpc-0322c2fee638556ed` 확인. 실습 VPC `vpc-04154fd66a328c8fc`와 불일치. |
| 조치 | 실습 VPC 및 Public Subnet을 선택하여 새 EC2 생성. 기존 PEM 키 재사용, SSH config의 IP를 새 퍼블릭 IP로 변경. |
| 결과 | 새 EC2의 프라이빗 IP `10.0.1.52` 확인. 새 IP로 SSH 호스트 키 확인 단계까지 진행되고, 장애 2 해결 이후 SSH 로그인 및 HTTP 접속 성공. |
| 재발 방지 | 인스턴스 시작 전 VPC, Subnet, SG, Public IP를 확인하는 체크리스트 사용. 생성 후 네트워킹 및 보안 탭을 검증. |

초기 실패는 TCP 연결 실패가 확인되었고 VPC 불일치도 확인되었으나, 초기 SG의 실제 규칙 화면이 없으므로 단독 차단 원인이 무엇이었는지는 확정하지 않는다. 기존 인스턴스 종료 여부도 별도 확인이 필요하다.

![VS Code SSH 실패](screenshots/06-vscode-ssh-error.png)

```text
PS> Test-NetConnection 16.179.106.55 -Port 22
경고: TCP connect to (16.179.106.55 : 22) failed
경고: Ping to 16.179.106.55 failed with status: TimedOut
RemotePort       : 22
PingSucceeded    : False
TcpTestSucceeded : False
```

![기본 VPC에 생성된 EC2](screenshots/07-wrong-vpc.png)

*위 초기 인스턴스의 VPC ID는 최종 인스턴스와 다르다. 초기 EC2 ID: `i-022686987728c6f40`.*

### 장애 2 — Windows PEM 파일 권한 오류

| 단계 | 실제 수행 내용 |
|---|---|
| 증상 | 새 EC2에는 연결되지만 SSH 사용자 인증 실패. |
| 가설 | PEM 파일에 현재 사용자 이외의 사용자/그룹 권한이 있어 OpenSSH에서 키 사용을 거부함. |
| 검증 | `UNPROTECTED PRIVATE KEY FILE`, `bad permissions`, `Permission denied (publickey)` 로그 확인. 오류에서 특정 추가 그룹 권한을 명시함. |
| 조치 | Windows `icacls`로 현재 사용자 읽기 권한 설정, 상속 권한 제거 및 문제 그룹 권한 제거. |
| 결과 | `ssh codyssey-aws` 실행 후 Ubuntu 환영 메시지 및 원격 쉘 프롬프트 확인. |
| 재발 방지 | PEM 파일을 사용자 전용 위치에 보관하고 접근 권한 점검. Git 저장소 및 공유 폴더에 키 파일을 올리지 않음. |

**조치 전 실제 오류 (PC 식별 정보 가림):**

```text
PS> ssh codyssey-aws
The authenticity of host '54.252.208.67 (54.252.208.67)' can't be established.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '54.252.208.67' (ED25519) to the list of known hosts.
Bad permissions. Try removing permissions for user: [PC name]\\CodexSandboxUsers ...
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions for '[local path]/codyssey-key.pem' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
Load key "[local path]/codyssey-key.pem": bad permissions
ubuntu@54.252.208.67: Permission denied (publickey).
```

**해결에 사용한 명령어 안내 (PC 이름 일반화):**

```powershell
$key = "$HOME\Downloads\codyssey-key.pem"
icacls $key /grant:r "$($env:USERNAME):(R)"
icacls $key /inheritance:r
icacls $key /remove "$env:COMPUTERNAME\CodexSandboxUsers"
icacls $key
ssh codyssey-aws
```

**조치 후 실제 로그:**

```text
파일을 처리했으며 0 파일은 처리하지 못했습니다.
PS> ssh codyssey-aws
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-1021-aws x86_64)
IPv4 address for ens5: 10.0.1.52
ubuntu@ip-10-0-1-52:~$
```

이 장애는 네트워크 문제와 인증 문제를 분리하여 검증한 사례이다. 첫 오류에서는 22번 포트 자체에 연결되지 않았으나, 새 EC2에서는 호스트 키 응답이 수신되었고 PEM 파일 권한 오류가 명확하게 표시되었다. 파일 권한 수정 이후 로그인에 성공하였다.

### 별도 이슈 — AWS 서울 리전 접근 제한

서울 리전에서 보안 그룹을 조회하려 했으나 프로젝트가 시드니 리전에 할당되어 있고 조직의 SCP(Service Control Policy)에 의해 접근이 거부되었다. 시드니로 복귀하여 기존 VPC를 찾고 실습을 이어갔다. SCP의 명시적 거부는 IAM 사용자에게 Allow를 추가하는 것만으로 해결할 수 없다. 유료 전환이나 조직 정책 변경은 수행하지 않았다. 과제의 서울 리전 제약과 충돌하므로 담당자에게 시드니 리전 대체 허용을 확인한다.

## 6. IAM 및 보안 검증 — 제출 전 보완

오류 화면에서는 계정의 `assumed-role/AccountFullAccessRole`을 사용하는 정황과 SCP 거부를 확인할 수 있다. 하지만 역할 이름만으로 AdministratorAccess 미부여 또는 최소권한 정책 적용을 증명할 수는 없다. 최종 EC2의 IAM 역할 칸이 `-`라는 것은 EC2에 인스턴스 역할이 연결되지 않았음을 나타낼 뿐, 콘솔을 사용하는 IAM 주체의 권한을 보여주는 것은 아니다.

- [ ] IAM 콘솔 또는 프로젝트 권한 화면에서 실제 사용자/Role과 연결 정책 확인
- [ ] EC2/VPC/SG 실습에 필요한 생성, 조회, 태그, 연결, 삭제 작업 중심으로 제한되었는지 확인
- [ ] AdministratorAccess 미부여 및 S3/RDS 등 불필요한 권한 미부여 여부 확인
- [ ] IAM 권한 수정이 불가능한 관리형 프로젝트라면 담당자에게 과제 요구사항 충족 방법 문의
- [x] 최종 SG 인바운드 화면에서 SSH 특정 공인 IP/32 및 HTTP 전체 IPv4 확인
- [x] 최종 Route Table의 IGW 경로 및 Subnet 명시적 연결 캡처
- [ ] 서울 리전 예외 허용 여부 확인

![IAM 역할 목록](screenshots/14-iam-roles.png)

*AccountFullAccessRole 및 AWS 서비스 역할 목록 확인. 이 화면은 연결된 정책의 내용까지 보여주지는 않는다.*

현재까지 수집한 자료만으로는 IAM 최소권한 평가를 완료했다고 주장할 수 없다. 다음 단계는 AccountFullAccessRole 이름을 클릭한 후 권한 탭에서 연결 정책과 JSON을 확인하는 것이다. 기존 관리형 역할은 임의 변경하지 않는다.

## 7. 리소스 정리 체크리스트

> **아래 항목은 실제 정리 후 체크한다.** 현재 제공된 마지막 증빙은 웹 페이지 접속 성공이며 삭제 완료 증거는 없다. 생성된 자료와 로그를 백업한 후 진행한다. 시드니 리전의 실습 리소스만 대상으로 하고 AWS 기본 VPC나 다른 프로젝트의 리소스는 삭제하지 않는다.

정리 일시: __________ (KST)

| 순서 | 리소스 및 조치 | 상태 / 증빙 |
|---|---|---|
| 1 | 최종 EC2 `i-00d9add0db757ae7c` → Terminate(종료) | 미확인 |
| 2 | 초기 EC2 `i-022686987728c6f40`도 Terminated 또는 이미 제거 확인 | 미확인 |
| 3 | EBS → 두 실습 EC2의 미사용 볼륨 포함 삭제 확인 | 미확인 |
| 4 | Elastic IP → 미생성 또는 연결 해제 후 Release | 미확인 (최종 EC2는 자동 할당 IP 사용) |
| 5 | NAT Gateway, ALB/ELB, RDS → 미생성 또는 삭제 확인 | 미확인 |
| 6 | 사용자 정의 Route Table → IGW 기본 경로 삭제, Subnet 연결 해제 | 미확인 |
| 7 | 실습 Subnet → 삭제 | 미확인 |
| 8 | 사용자 정의 Route Table 및 실습 SG → 삭제 | 미확인 |
| 9 | IGW `igw-0f00f27ee87899a00` → Detach 후 삭제 | 미확인 |
| 10 | 실습 VPC `vpc-04154fd66a328c8fc` → 삭제 | 미확인 |
| 11 | 실습 전용 Key Pair → 다른 서버에서 미사용 시 삭제 | 미확인 |
| 12 | IAM 사용자/정책 → 직접 생성한 실습 전용 리소스만 관리자 권한으로 정리 | 해당 여부 미확인 |
| 13 | Billing Dashboard / Cost Explorer → 리소스와 비용 확인 | 미확인 |

### 필수 항목 체크

- [ ] EC2 — 기존 및 최종 인스턴스 종료 확인
- [ ] EBS — 실습용 볼륨 잔존 없음 확인
- [ ] Elastic IP — 미생성 또는 Release 확인
- [ ] Internet Gateway — Detach 및 삭제 완료
- [ ] VPC — 사용자 정의 VPC 삭제 완료

**정리 근거를 남기는 방법:** 각 콘솔에서 실습 리소스 ID 또는 이름으로 검색하여 종료/삭제 여부를 확인하고 화면을 `screenshots/`에 추가한다. Billing 반영은 지연될 수 있고 이전 사용량은 삭제해도 청구될 수 있으므로, 정리 완료와 비용 0원은 동일하지 않다. EC2 Stop만으로는 EBS 등의 비용이 계속 발생할 수 있다. 계정의 무료 혜택 또는 크레딧 적용 여부도 별도 확인한다.

## 8. 평가 문항 대비 — 17문항 모범 구술 답변

아래는 제공된 평가 문항 순서대로 정리한 구술 답변이다. **확인하지 않은 부분은 직접 확인 후 완료형으로 바꿔 말한다.**

### 항목 1 — 실습 결과 확인

**1-1. VPC, Public Subnet, IGW, Route Table이 구성되어 있는가?**

> 직접 만든 VPC에 Public Subnet을 생성하고 Internet Gateway를 연결했습니다. Route Table에 0.0.0.0/0 → IGW 기본 경로를 설정했고 실습 서브넷에 명시적으로 연결했습니다. 콘솔에서 활성 상태를 확인했으며 SSH 및 외부 웹 접속에도 성공했습니다.

**1-2. EC2에 SSH로 접속 가능하며 웹 서버가 실행 중인가?**

> 네. Windows PowerShell에서 SSH 키를 사용해 Ubuntu EC2에 접속했습니다. Nginx를 설치하고 `systemctl status nginx`에서 active (running)을 확인했으며 `curl -I http://localhost` 결과 HTTP 200을 확인했습니다.

**1-3. 보안 그룹은 필요한 포트만 허용하고 SSH는 특정 IP로 제한하는가?**

> 공개 웹 서비스에는 TCP 80을 전체 IPv4에 허용하고, 서버 관리용 TCP 22는 관리자 공인 IP/32만 허용하는 방식으로 설계했습니다. 최종 EC2 보안 화면에서 두 규칙만 존재하는 것을 확인했습니다.

**1-4. 외부 접속은 어떤 방식으로 검증했는가?**

> A 방식인 브라우저 접속을 선택했습니다. 외부 PC에서 EC2의 퍼블릭 IP로 접속하여 Welcome to nginx! 페이지가 정상적으로 표시되는 것을 확인했습니다. 내부 curl의 200 응답도 별도로 확보했습니다.

**1-5. EC2/EBS/EIP/IGW/VPC 등 5종 정리를 완료했는가?**

> 정리 체크리스트에 필수 5종을 기록했습니다. 실습 증빙을 보존한 뒤 EC2를 종료하고 볼륨 및 IP가 남았는지 확인한 다음 IGW와 VPC를 정리하겠습니다. 완료 여부는 실제 콘솔 캡처를 근거로 기록합니다. (삭제 후에는 실제 결과를 설명.)

### 항목 2 — 설계 이유 및 흐름

**2-1. 외부 → IGW → Subnet → EC2 흐름을 설명하시오.**

> 외부 클라이언트가 EC2의 퍼블릭 IP로 요청하면 IGW를 통해 VPC에 들어옵니다. Subnet의 네트워크 경로와 Security Group의 허용 조건을 만족하면 Nginx가 요청을 처리합니다. 응답 트래픽은 Route Table의 IGW 기본 경로를 사용하여 외부에 반환됩니다.

**2-2. 보안 그룹 규칙을 어떤 기준으로 최소화했는가?**

> 외부에 공개해야 하는 웹 서비스 포트와 관리자만 접근해야 하는 포트를 구분했습니다. HTTP 80은 전체 IPv4에 허용하고 SSH 22는 제 공인 IP로 제한합니다. DB와 기타 불필요한 인바운드 포트는 허용하지 않습니다. 최종 EC2 보안 화면에서 실제 적용을 확인했습니다.

**2-3. A/B 중 무엇을 선택했고 어떻게 구성했는가?**

> A 방식을 선택했습니다. Nginx 기본 페이지를 사용하면 추가 API를 개발하지 않고도 인터넷 경로, 보안 그룹, EC2 웹 서버가 함께 정상 작동하는지 확인할 수 있기 때문입니다. 퍼블릭 IP와 HTTP 포트를 설정하고 브라우저로 접속했습니다.

**2-4. 리소스를 어떤 기준으로 추적·정리했는가?**

> `codyssey-`라는 이름 접두어를 사용했고, 리소스 ID와 종류를 통합 보고서에 기록했습니다. 생성 시 이름 태그와 체크리스트를 활용하고, 정리 시 실습 리소스만 식별하여 의존성 순서대로 삭제합니다. 공통 Project 태그 적용 여부는 별도로 확인합니다.

### 항목 3 — 원리 및 보안 이해

**3-1. 0.0.0.0/0 → IGW가 필요한 이유는?**

> 0.0.0.0/0은 모든 IPv4 목적지에 해당하는 기본 경로입니다. 더 구체적인 경로에 해당하지 않는 외부 트래픽을 IGW로 전달합니다. 이 경로가 없으면 퍼블릭 IP가 있어도 일반적인 인터넷 통신을 할 수 없습니다. Public Subnet은 IGW로 직접 라우팅되는 서브넷을 의미합니다.

**3-2. Security Group과 IAM의 차이 및 최소권한 원칙은?**

> Security Group은 IP, 포트, 프로토콜을 기준으로 네트워크 트래픽을 제어합니다. IAM은 AWS 사용자나 역할이 EC2 생성, 삭제 등 어떤 API 작업을 수행할 수 있는지 제어합니다. 최소권한은 필요한 접근과 작업만 허용하여 침해나 실수의 피해 범위를 줄이는 원칙입니다. 이번 계정에서 실제 적용된 IAM 정책은 별도 검증이 필요합니다.

**3-3. SSH 또는 DB 포트를 0.0.0.0/0에 열면 안 되는 이유와 대안은?**

> 인터넷의 누구나 접속을 시도할 수 있어 무차별 대입 공격이나 취약점 악용 가능성이 커집니다. SSH는 관리자 IP/32만 허용하거나 적절한 IAM과 네트워크 조건을 갖춘 Session Manager를 사용합니다. DB는 Private Subnet에 두고 애플리케이션 서버의 SG에서만 접근하도록 제한합니다.

**3-4. 트러블슈팅에서 가설 → 검증 순서를 유지한 이유는?**

> 여러 설정을 한꺼번에 바꾸면 원인과 해결책을 구분하기 어렵기 때문입니다. 첫 SSH 장애는 TCP 22 테스트 결과와 VPC ID를 비교하여 네트워크 배치 문제를 확인했고, 다음 장애는 PEM 권한 오류 로그를 확인하여 파일 권한을 수정했습니다. 그 뒤 SSH에 성공하여 조치 결과를 확인했습니다.

### 항목 4 — 장애 대응과 응용

**4-1. 외부 접속이 안 될 때 어떤 순서로 점검하는가?**

> 먼저 IGW 연결과 Route Table 및 Subnet 연결을 확인합니다. 그다음 Security Group의 대상 포트와 소스 IP를 확인하고 퍼블릭 IP/DNS가 올바른지 확인합니다. 이후 서버 프로세스, 리스닝 포트, localhost 응답 및 로그를 확인합니다. 필요하면 NACL과 OS 방화벽도 점검합니다. SSH의 경우 TCP 연결이 되면 사용자명과 키 권한을 따로 확인합니다.

**4-2. IAM 권한이 부족할 때 어떻게 최소 범위를 찾는가?**

> 오류 메시지에서 거부된 API Action과 리소스 및 정책 유형을 확인합니다. CloudTrail과 IAM 정책 등을 검토하고 필요한 작업만 추가한 후 재검증합니다. SCP나 명시적 Deny가 원인이라면 일반 IAM Allow로 우회할 수 없으므로 관리자에게 필요한 범위만 요청합니다. 이번 서울 리전 오류는 SCP 명시적 거부 사례였습니다.

**4-3. 트래픽 증가로 인스턴스를 2대로 늘려야 한다면?**

> 먼저 CloudWatch에서 CPU, 네트워크와 응답 지연을 확인해 병목을 판단합니다. 현재는 단일 EC2가 모든 요청을 처리하고 단일 장애점이 되므로 ALB와 Target Group을 추가하여 두 인스턴스에 HTTP 요청을 분산하겠습니다. ALB는 서로 다른 가용 영역의 두 서브넷 이상에 배치하고, 가능하면 EC2도 서로 다른 AZ에 배치합니다. Health Check와 Auto Scaling을 적용하면 가용성과 확장성을 개선할 수 있습니다. 현재 실습에서는 비용 절감을 위해 ALB를 생성하지 않았습니다.

**4-4. Billing에 예상치 못한 비용이 발생하면?**

> Billing 또는 Cost Explorer에서 비용 발생 서비스와 리전을 확인하고 EC2, 미사용 EBS, 공인 IPv4/EIP, NAT Gateway, ALB, RDS 등을 우선 점검합니다. 실습용 리소스만 삭제한 후 Billing 반영 시차를 고려해 다시 확인하고 AWS Budgets로 비용 알림을 설정할 수 있습니다.

## 9. 추가 구술 대비 핵심 명령어와 개념

### 초보자용 네트워크 기초

| 개념 | 쉽게 설명하면 |
|---|---|
| IP | 네트워크에서 컴퓨터를 찾는 주소 |
| 포트 | 컴퓨터 내부의 통신 서비스를 구분하는 번호 (0~65535) |
| SSH 22 | 암호화된 원격 접속; PEM 개인 키 인증 사용 |
| HTTP 80 | 브라우저에서 일반 웹 페이지를 요청하는 기본 포트 |
| HTTPS 443 | TLS로 암호화된 웹 통신의 기본 포트 |
| Public IP | 인터넷에서 접근할 때 사용하는 주소 |
| Private IP | VPC 내부에서 사용하는 주소 |
| 0.0.0.0/0 | 모든 IPv4 주소 범위; 라우팅에서는 기본 경로, SG에서는 전체 IP 허용 |
| /32 | 정확히 하나의 IPv4 주소 |
| Inbound / Outbound | 들어오는 통신 / 나가는 통신 |

**꼬리 질문: SSH를 내 IP로 제한하면 내 노트북만 접속 가능한가?**

아니다. Security Group은 기기가 아니라 출발지 공인 IP를 검사한다. 일반적인 Wi-Fi 공유기에서는 여러 기기가 NAT를 통해 같은 공인 IP를 공유하므로 다른 기기도 SSH 접속을 시도할 수 있다. 실제 로그인에는 올바른 개인 키와 사용자 인증이 별도로 필요하다. 다른 Wi-Fi로 이동하면 공인 IP가 바뀔 수 있으므로 SSH 허용 범위를 현재 공인 IP/32로 갱신한다.

**꼬리 질문: 포트만 열면 접속 가능한가?**

아니다. 네트워크 경로, 보안 그룹, 운영체제 방화벽 및 해당 포트를 리스닝하는 서비스가 모두 정상이어야 한다. SSH는 사용자 인증도 필요하다.



| 질문 | 짧은 답변 |
|---|---|
| 퍼블릭 IP와 프라이빗 IP의 차이? | 퍼블릭 IP는 외부 인터넷에서 접근하는 주소, 프라이빗 IP는 VPC 내부 주소. |
| IGW만 연결하면 인터넷 접속 가능한가? | 아니오. 서브넷 라우팅, 퍼블릭 IP, SG/NACL 등의 조건이 필요하다. |
| SG와 NACL의 차이? | SG는 인스턴스 네트워크 인터페이스 수준에서 상태 저장 방식, NACL은 서브넷 수준에서 상태 비저장 방식으로 Allow/Deny를 적용한다. |
| PEM 키와 IAM의 차이? | PEM은 Linux SSH 인증에 사용하며 IAM은 AWS API/콘솔 권한을 관리한다. |
| 왜 다른 VPC의 SG가 안 보였나? | 기본적으로 SG와 EC2 네트워크 인터페이스가 같은 VPC에 있어야 하기 때문이다. |
| localhost 200의 의미? | 서버 내부의 웹 프로세스가 요청을 정상 처리함을 확인. 외부 접속 성공까지 증명하지는 않는다. |
| HTTP 200의 의미? | HTTP 요청을 정상적으로 처리했다는 응답 상태 코드. |
| Stop vs Terminate? | Stop은 서버 실행을 중단하고 디스크가 남을 수 있음. Terminate는 인스턴스를 제거하며 설정에 따라 EBS도 삭제됨. |

```bash
# 복습 및 추가 점검 명령어 (아래 전체를 실행한 기록은 아님)
whoami
hostname -I
curl -I https://example.com
systemctl is-active nginx
curl -I http://localhost
sudo ss -lntp | grep ':80'
sudo tail -n 20 /var/log/nginx/access.log
sudo tail -n 20 /var/log/nginx/error.log
```

```powershell
# Windows에서 EC2의 SSH/HTTP 연결을 확인하는 명령어 (서버가 실행 중일 때)
Test-NetConnection 54.252.208.67 -Port 22
Test-NetConnection 54.252.208.67 -Port 80
curl.exe -I http://54.252.208.67
```

### 평가 직전 30초 요약 답변

> VPC와 Public Subnet을 생성하고 IGW를 연결하여 EC2 기반의 웹 서비스 인프라를 구축했습니다. 처음에는 기본 VPC에 인스턴스를 잘못 생성하여 SSH 연결에 실패했고, VPC ID를 비교한 뒤 올바른 VPC에 재생성했습니다. 이후 Windows PEM 권한 오류를 로그로 확인하고 수정하여 SSH에 성공했습니다. Nginx를 설치한 뒤 외부 인터넷 연결과 localhost HTTP 200 응답을 확인했으며 실제 브라우저에서도 정상 페이지를 확인했습니다. 계정에서 서울 리전 사용이 제한되어 시드니에서 실습했고, 최종 라우팅과 보안 규칙은 확인했고, IAM 최소권한 및 리소스 정리는 별도로 확인해야 합니다.

## 10. 제출 안내 및 자료 구성

요청에 따라 설명, 로그, 트러블슈팅 및 체크리스트를 **Markdown 한 파일(이 README.md)**로 통합하였다. 아키텍처는 PNG, 콘솔 및 브라우저 증빙은 `screenshots/`에 포함하였다. 원본 평가 문항은 아래에 첨부하였다.

![평가 문항 원본](screenshots/00-evaluation.png)

과제의 원래 파일명 규격은 `docs/troubleshooting.md`, `docs/cleanup-checklist.md`를 별도로 요구한다. 실제 업로드 규격이 엄격하다면 본 문서의 §5 및 §7을 각각 해당 경로로 분리하고, §7은 정리 완료 근거를 추가한 후 제출한다. 현재 통합본은 해당 두 파일을 별도로 생성하지 않았다. 외부 접속 스크린샷은 실제 증빙이고, 터미널 로그는 채팅에 입력한 실제 출력의 발췌본이다. 개인 정보가 포함된 부분은 가렸으며 PEM 키와 비밀번호는 포함하지 않았다.
