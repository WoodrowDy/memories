---
title: NCP Secure Access — VPN 전환 설정과 운영
aliases: [Secure Access, SA, NCP VPN]
created: 2026-12-16
updated: 2026-12-16
tags: [infra/ncp, infra/network]
status: growing
---

# Secure Access 정리

네이버 클라우드 SSL VPN 종료(민간 2027-01-21, 공공 2027-02-23)에 따라 Secure Access(SA)로 전환한 내용 정리.

## 1. 계정 구조

SA는 계정을 용도별로 나눠서 쓴다.

| 구분 | 조건 | 할 수 있는 것 | VPN 접속 |
|---|---|---|---|
| 관리 계정 | 아래 4개 정책 중 하나 이상 보유 | NCP 콘솔, SA 매니저 | 불가 |
| VPN 계정 | 아래 4개 정책 없음 | SA 에이전트 접속 (+ 붙인 상품 정책 범위의 콘솔 작업) | 가능 |

Users(VPN 사용자)로 등록할 수 없는 정책

- `NCP_ADMINISTRATOR`
- `NCP_INFRA_MANAGER`
- `NCP_VPC_SECURE_ACCESS_MANAGER`
- `NCP_VPC_SECURE_ACCESS_VIEWER`

VPN 계정에 위 정책이 붙으면 Users에서 자동으로 빠진다. 서브 계정 권한 자체는 그대로 남는다.

SA 매니저 권한

- 같이 관리: `NCP_VPC_SECURE_ACCESS_MANAGER`
- 조회만: `NCP_VPC_SECURE_ACCESS_VIEWER`
- `NCP_ADMINISTRATOR` 보유 계정은 별도 부여 없이 매니저 접속 가능

VPN 계정 생성 시

- 이메일 필수 (접속키와 에이전트 설치 링크가 메일로 발송됨)
- 콘솔 접근만 켜고 API Gateway 접근은 끔
- 처음 로그인할 때 NCP 포털에서 2차 인증 설정
- 정책이 하나도 없는 서브 계정은 콘솔 로그인이 막힐 수 있으므로, 로그인이 안 되면 4개 정책 외의 가벼운 조회 정책(예: `NCP_OBJECT_STORAGE_VIEWER`)을 붙인다

공공과 민간은 플랫폼이 달라서 같은 아이디로 각각 만든다. 비밀번호와 2차 인증도 각각 설정한다.

## 2. VPN이 필요한 작업

| 작업 | VPN | 필요한 것 |
|---|---|---|
| 서버 SSH | 필요 | SA 규칙 + 서버 ACG |
| 내부 DB 접속 | 필요 | SA 규칙 + DB ACG + DB 계정 |
| SourceCommit | 불필요 | `NCP_SOURCECOMMIT_MANAGER` 또는 VIEWER |
| Object Storage | 불필요 | `NCP_OBJECT_STORAGE_MANAGER` 또는 VIEWER |
| Auto Scaling | 불필요 | `NCP_VPC_AUTOSCALING_MANAGER` 또는 VIEWER |

상품별 정책은 Users 등록을 막지 않으므로 VPN 계정에 붙여도 된다.

## 3. 접속 흐름

```
내 PC (에이전트, VPN 계정 로그인)
  → Secure Gateway (출발지를 게이트웨이 IP로 바꿔서 전달)
  → 관문 1: SA 접근 규칙 (어디로 나갈 수 있나)
  → 관문 2: 대상 서버·DB ACG 인바운드 (누구를 받아주나)
  → 서버 / DB
```

두 관문이 모두 열려 있어야 접속된다.

- 관문 1은 SA 매니저 → Network Access → Rules에서 설정한다. 기본은 전부 차단이고, 등록한 Allow 규칙만 허용된다.
- 관문 2는 NCP 콘솔의 대상 ACG에서 설정한다. 게이트웨이가 출발지를 자기 IP로 바꿔 보내므로 접근 소스에 VPN IP Pool 대역을 넣으면 동작하지 않는다. 게이트웨이 ACG 또는 게이트웨이 서브넷 대역을 넣는다.
- 게이트웨이 자체 ACG(자동 생성, 메모 `Secure Access Default ACG`)는 아웃바운드가 전부 열려 있어 손대지 않는다.
- 이 구조 때문에 VPC 라우트 테이블에 VPN 대역 규칙을 추가할 필요는 없다.

## 4. 환경별 설정값

### 공공 (CI)

| 항목 | 값 |
|---|---|
| 접속키 | `ci-***` |
| VPC | `kpec***-vpc` (`10.***.***.0/16`) |
| VPN IP Pool | `10.***.***.0/23` |
| 게이트웨이 서브넷 | `ci-***-subnet` (Public) |
| 게이트웨이 ACG | `sa-acg-***` |
| 로그 보관 | Chaser·버킷 `ci-***-log`, JSON |

대상 ACG 인바운드

| 대상 | 접근 소스 | 포트 |
|---|---|---|
| Cloud DB for PostgreSQL (`cloud-postgresql-***`) | `sa-acg-***` | 5432 |
| 앱 서버 (`kpec***-app-acg`) | `sa-acg-***` | 22 |

### 민간 (민방위 v1)

| 항목 | 값 |
|---|---|
| 접속키 | `kpec-***` |
| VPN IP Pool | `172.***.***.0/23` |
| 게이트웨이 서브넷 | `10.***.***.0/28` |

대상 ACG 인바운드

| 대상 | 접근 소스 | 포트 |
|---|---|---|
| 서버 (`kpec-***` ACG 적용 서버) | 게이트웨이 서브넷 | 22 |
| 운영 DB (`cloud-mysql-***`) | 게이트웨이 서브넷 | 3306 |

SA 접근 규칙은 DB를 `/32`로 열어 두었다. Cloud DB 도메인이 가리키는 IP가 바뀌면 규칙도 함께 갱신해야 한다. 운영 DB 도메인(`db-***.vpc-cdb.ntruss.com`)의 실제 IP는 `nslookup`으로 확인한다.

## 5. 에이전트 사용

- 한 프로그램 안에 민간망·공공망 탭이 나뉘어 있다.
- 리전 선택 → 접속키 입력 → 서브 계정으로 로그인 → 자격 증명 선택 → 연결
- 민간과 공공은 동시에 연결할 수 없다. 필요한 쪽으로 전환해서 쓴다.
- SA 접근 규칙을 바꾼 뒤에는 연결 해제 → 로그아웃 → 재로그인해야 반영된다. ACG 변경은 재접속 없이 바로 적용된다.
- VPN 접속 중 인터넷 차단은 매니저 → Global Policies → Device → Endpoint 인터넷 차단에서 바꾼다. 기본값은 차단이다.

## 6. 사람·서버 추가할 때

새 사람

1. 각 플랫폼 Sub Account에 VPN 계정 생성 (이메일 입력, 4개 정책 없음)
2. SA 콘솔 → Users에 추가
3. 매니저 → Network Access → Rules의 Source에 추가
4. 메일로 받은 링크로 에이전트 설치 후 로그인

새 서버·DB

1. 대상 ACG 인바운드에 게이트웨이 ACG(또는 게이트웨이 서브넷) + 필요한 포트 추가
2. SA 접근 규칙의 목적지·포트에 포함돼 있는지 확인

## 7. 문제 해결

| 증상 | 확인할 곳 |
|---|---|
| 에이전트에 "목적지 없음", 연결 버튼 비활성화 | 매니저 → Network Access → Rules에 이 사용자 규칙이 있는지 |
| VPN은 연결됐는데 타임아웃 | 대상 ACG 인바운드 소스가 게이트웨이 ACG(또는 게이트웨이 서브넷)인지 |
| 특정 DB만 타임아웃 | `nslookup`으로 DB 도메인 IP 확인 후 SA 규칙에 그 IP가 있는지 |
| 타임아웃이 아니라 Access denied | DB 사용자의 접속 허용 호스트 |
| VPN 켜면 인터넷이 안 됨 | Global Policies → Endpoint 인터넷 차단 |

점검 명령어

```
ifconfig | grep inet           # VPN IP 할당 확인
netstat -rn | grep 10.          # 목적지 경로가 utun으로 잡혔는지
nslookup DB도메인               # DB 실제 IP
nc -vz -G 5 IP 포트             # 포트까지 닿는지
```

## 8. 남은 작업

- SA 접근 규칙 포트를 실제 쓰는 것만 남기기
- 기존 SSL VPN 해지 (민간 2027-01-21, 공공 2027-02-23 전)
- SSL VPN 해지 후 ACG의 기존 SSL VPN 대역 규칙 삭제
