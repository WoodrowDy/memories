---
title: NCP Auto Scaling 구축 (NestJS + 로드밸런서)
aliases: [NCP 오토스케일링, 오토스케일링 구축, NCP ASG, ncp auto scaling, 스케일아웃]
created: 2026-12-24
updated: 2026-12-28
tags: [infra/ncp, infra/auto-scaling, infra/cicd]
status: growing
---

# NCP Auto Scaling 구축 (NestJS + 로드밸런서)

> 서버를 늘릴 때마다 이미지를 만들고 손으로 붙이던 일을 없애려고, 2026-12-24에 개발 환경을 오토스케일링으로 옮긴 기록이다. 12-28에 WAF와 사설 로드밸런서가 앞에 추가되어 ASG를 다시 만들었다. 운영에 같은 구성을 만들 때 다시 본다.

이 저장소는 GitHub에 올라가므로 회사 이름, 서버 IP, DB 주소, 접속 주소, 실제 리소스 이름은 적지 않고 역할로 바꿔 썼다.

---

## 핵심

- **Target Group을 먼저 만들고, Auto Scaling Group(ASG)을 생성할 때 지정한다.** 만든 뒤에는 수정 화면에서 붙일 수 없다.
- **ASG는 서버 바로 앞에 있는 Target Group에 연결한다.** WAF가 있으면 공인이 아니라 사설 로드밸런서의 Target Group이다.
- 앱이 정상인데 `DOWN`이면 **ACG가 그 로드밸런서 대역을 허용하는지**부터 본다.
- 새 서버에 앱이 자동으로 깔리려면 **그 ASG를 대상으로 SourceDeploy 배포를 한 번 해 둬야 한다.**
- 앱을 1개만 띄우면 2vCPU 서버의 평균 CPU가 70%에 닿기 어렵다. **PM2 cluster로 CPU 수만큼 띄운다.**
- ASG를 새로 만들면 배포 대상, 감시 대상, Event Rule 액션을 **모두** 새 ASG로 바꾼다.
- 증설 요청부터 앱 배포까지 약 3분 걸렸다. CPU 부하로 자동 증설되는 것은 아직 확인하지 못했다.

---

## 1. 최종 구조

### 요청 흐름

```
[클라이언트]
      │
      ▼
[공인 로드밸런서]  Target Group의 대상은 WAF
      │
      ▼
[WAF]
      │
      ▼
[사설 로드밸런서]
      │
      ▼
[사설 Target Group :80]  ← HEAD /api/health 로 상태 확인
      │
      ▼
[ASG 서버 1~3대]
└─ nginx :80
   └─ NestJS :9991 (PM2 cluster)
      └─ MySQL 8.4
```

### 배포 흐름

```
[develop push]
      │
      ▼
[SourcePipeline]
      │
      ▼
[SourceBuild]  Node 24
      │
      ▼
[SourceDeploy]  ASG 전용 스테이지
      │
      ▼
[ASG에 속한 서버]
```

### 증설 흐름

```
[Cloud Insight]  평균 CPU 70% 이상, 2분
      │
      ▼
[Event Rule 액션]  ASG 증설 정책 실행
      │
      ▼
[ASG]  서버 1대 생성
      │
      ▼
[init 스크립트]  Node, nginx, PM2 설치
      │
      ▼
[SourceDeploy]  앱 자동 배포
      │
      ▼
[사설 Target Group]  자동 등록, UP이면 요청 받음
```

CPU 부하로 시작되는 첫 단계와, 사설 Target Group에 증설 서버가 등록되는 마지막 단계는 아직 확인하지 못했다.

서버가 늘어날 때는 빌드를 다시 하지 않는다. ASG가 서버를 만들고, init 스크립트가 프로그램을 설치한 뒤, SourceDeploy가 앱을 자동으로 배포한다.

기존 개발 서버에서는 이 앱만 중지했고, 기존 파이프라인의 push 자동 실행도 껐다. 다른 서비스가 같은 서버를 쓰고 있어 서버는 켜 두었다.

WAF는 계약 정보를 몰라 세부 구성은 차후 확인한다. ASG를 어느 Target Group에 연결할지가 WAF 구성에 따라 달라지므로, 다른 환경에 만들 때는 이것부터 확인한다.

---

## 2. 설정값

### 서버와 ASG

| 항목 | 값 |
|---|---|
| 서버 | Rocky 8.10, 2vCPU / 4GB, Node 24.24.0 |
| Launch Configuration | 위 이미지 + 영문 init 스크립트 |
| 최소 / 최대 / 기대 용량 | 1 / 3 / 1 |
| 기본 쿨다운 | 300초 |
| 헬스 체크 유형 | 로드밸런서 |
| 헬스 체크 보류 기간 | 900초 |

### 네트워크

| 항목 | 값 |
|---|---|
| Target Group | HTTP 80, 경로 `/api/health` |
| 상태 확인 주기 | 30초 간격, 2회 성공하면 정상 |
| 서버 ACG | **사설** 로드밸런서 서브넷 대역에서 오는 TCP 80 허용 |
| 사람 접속 | Secure Access용 ACG를 함께 적용 |

### 증설과 축소

| 구분 | 조건 | 동작 | 정책 쿨다운 |
|---|---|---|---|
| 증설 | 평균 CPU 70% 이상, 2분 | 1대 추가 | 600초 |
| 축소 | 평균 CPU 30% 이하, 15분 | 1대 감소 | 300초 |

조건은 Cloud Insight 템플릿의 `avg_cpu_used_rto`에 AVG로 걸었다. Event Rule의 액션이 ASG 정책을 실행하고, 리마인드는 설정하지 않았다.

서버가 이미 최소 용량인 1대여도 CPU가 30% 이하면 축소 알림은 온다. 이때는 줄일 서버가 없으므로 아무 일도 일어나지 않는다.

축소 조건은 자동 축소를 테스트할 때만 3분으로 두었고, 테스트가 끝난 뒤 15분으로 바꿨다.

### 빌드와 배포

SourceDeploy 시나리오는 아래 순서로 실행한다.

1. root로 기존 `dist` 삭제
2. `build.zip`의 내용을 앱 폴더에 배포
3. root로 앱 폴더 소유자 변경
4. 앱 계정으로 `yarn install --frozen-lockfile`
5. 앱 계정으로 PM2 재시작
6. `/api/health`가 연속 3번 성공하면 `HEALTH_OK`를 남기고, 실패하면 배포를 실패로 끝낸다

4번에서 `postinstall.sh`가 없다는 오류가 나오지만 예상된 것이다. 빌드 결과물에 `scripts` 폴더가 없기 때문이다. 대신 필요한 모듈이 설치됐는지 검사하고 넘어간다.

### DB

신규 서버는 새로 만든 MySQL 8.4.11을 쓴다. 저장소의 환경 파일은 그대로 두고, SourceBuild의 빌드 전 명령에서 `sed`로 DB 주소만 바꾼다. 데이터는 2026-12-24 15:43 기준 복사본이고, 이후 기존 DB와 동기화되지 않는다. 따라서 **마이그레이션은 두 DB에 각각 적용한다.**

---

## 3. 다시 만들 때의 순서

1. init 스크립트를 준비한다. NCP에 등록하는 스크립트에는 한글을 쓸 수 없다.
2. 서버 1대에서 init 스크립트와 앱 실행을 먼저 검증한다.
3. **요청이 서버에 오기까지의 경로를 확정한다.** WAF가 있으면 공인 LB → WAF → 사설 LB 순서로 만들고, 사설 Target Group을 준비한다.
4. ASG가 쓰는 ACG에 **사설 로드밸런서 대역**의 TCP 80을 허용한다.
5. Launch Configuration을 만든다.
6. **ASG를 만들면서 헬스 체크 유형을 로드밸런서로 고르고 Target Group을 지정한다.**
7. SourceDeploy에 ASG를 대상으로 하는 스테이지와 시나리오를 만든다.
8. **보류 기간 15분 안에 앱을 직접 한 번 배포한다.** 첫 서버에는 앱이 자동으로 깔리지 않는다.
9. Target Group에서 새 서버가 `UP`인지 확인한다.
10. ASG에 증설·축소 정책을 만든다.
11. Cloud Insight에 감시 대상 그룹, 조건 템플릿, Event Rule을 만들고 액션을 정책에 연결한다. 알림 받을 사람도 확인한다.
12. 기대 용량을 2로 올려 새 서버에 앱이 자동 배포되는지 본다.
13. 기존 고정 서버를 Target Group에서 빼고, 바로 파이프라인의 배포 대상을 ASG 스테이지로 바꾼다.
14. 주소가 정상 응답하면 고정 서버를 정지한다. 되돌릴 때 쓰도록 반납하지 않는다.

### 운영 중인 ASG를 새 ASG로 바꿀 때

새것을 먼저 연결하고, 정상인 것을 본 뒤에 옛것을 끊는다.

1. 새 ASG를 만들고 15분 안에 앱을 배포한다.
2. Target Group에서 새 서버가 `UP`인지 확인한다. 이때 옛 서버도 함께 요청을 받는다.
3. Event Rule의 감시 대상과 액션을 새 ASG로 바꾼다.
4. Target Group에서 옛 서버를 빼고 요청이 정상인지 확인한다.
5. 옛 ASG의 용량을 0 / 0 / 0으로 바꾼다. 서버를 직접 정지하면 ASG가 새 서버를 또 만든다.
6. 서버가 0대가 되면 옛 ASG를 삭제한다. Launch Configuration은 새 ASG도 쓰므로 지우지 않는다.

환경마다 앱 포트, DB 주소, 점검 주소가 다르므로 init 스크립트의 환경별 값을 확인한다.

---

## 4. 겪은 문제

### Target Group을 나중에 붙일 수 없었다

ASG를 먼저 만들고 나중에 로드밸런서를 연결하려 했다. 수정 화면에는 Target Group 칸이 없었고, 수정 API에도 해당 항목이 없었다. Target Group을 지정한 ASG를 새로 만들고, 연결된 설정을 옮긴 뒤 기존 ASG를 지웠다.

되돌리기 어려운 설정은 만들기 전에 문서부터 확인한다.

### WAF가 추가되자 ASG가 엉뚱한 곳에 묶여 있었다

ASG를 공인 Target Group에 연결해 둔 상태에서 앞에 WAF와 사설 로드밸런서가 추가됐다. 담당자가 사설 Target Group에 현재 서버를 직접 등록해 둬서 요청은 정상으로 처리됐다. 하지만 서버가 교체되면 새 서버는 공인 쪽에 등록되고, 요청을 받는 사설 쪽에는 들어가지 않는 구조였다.

평소에는 드러나지 않는 문제다. **지금 되는지보다 서버가 바뀐 뒤에도 되는지를 확인한다.** 사설 Target Group을 지정한 ASG를 새로 만들어 해결했다.

요청이 어디를 거쳐 오는지는 서버에서 직접 볼 수 있다.

```bash
sudo timeout 60 tcpdump -nn -i any tcp dst port 80 and dst host <서버 IP>
```

출발지가 사설 로드밸런서 대역이면 사설 로드밸런서를 거쳐 온 것이다.

### 앱은 정상인데 Target Group에서 DOWN이었다

배포 로그의 헬스체크는 성공했는데 Target Group에서는 `TCP TIMEOUT`이었다. 사설 로드밸런서 대역을 허용하는 규칙이 기존 서버에만 붙은 ACG에 있었고, 새 서버에는 그 ACG가 없었다.

서버 하나에 ACG를 덧붙이면 다음 서버에서 또 막힌다. **ASG가 만드는 모든 서버에 붙는 ACG에 규칙을 추가**했더니 ASG를 다시 만들지 않고 해결됐다.

### 규칙 하나가 옛 ASG를 가리키고 있었다

감시 대상은 새 ASG로 바꿨지만 증설 규칙의 액션은 옛 ASG에 남아 있었다. 이 상태로 옛 ASG를 지웠다면 증설이 동작하지 않았을 것이다. 감시 대상과 액션은 따로 설정하므로 둘 다 확인한다.

### 앱이 1개만 떠 있었다

init 스크립트의 PM2 설정이 `fork`, `instances: 1`이었다. 서버는 2vCPU인데 앱 하나는 주로 CPU 하나만 쓰므로 서버 평균이 50% 근처에 머물 가능성이 컸다. 배포 후 명령에서 `cluster`, `max`로 바꾸도록 했고, 배포 로그에서 앱 2개가 뜬 것을 확인했다.

**init 스크립트 자체는 아직 고치지 않았다.** 지금은 배포 명령이 매번 보정한다. 다른 환경을 만들 때는 init 스크립트부터 고친다.

### root로 SSH 접속이 안 됐다

22번 포트나 비밀번호 문제가 아니었다. 서버 이미지가 root의 SSH 로그인을 막아 둔 것이다. 콘솔의 서버 접속 콘솔은 SSH를 거치지 않으므로 root로 들어갈 수 있다.

```bash
# 서버 접속 콘솔에서 root로
passwd admuser

# 내 컴퓨터에서
ssh admuser@<서버 IP>
```

막는 설정은 `/etc/ssh/sshd_config`의 `PermitRootLogin no`이고, 보안을 위해 그대로 둔다. root 권한은 접속한 뒤 `sudo -i`로 얻는다.

비밀번호는 그 서버에만 적용된다. ASG가 서버를 새로 만들면 다시 해야 한다. 근본 해결은 init 스크립트에 SSH 공개키를 등록하는 것이고, 아직 적용하지 않았다.

### 서버를 정지하자 ASG가 교체해 버렸다

ASG에 속한 서버를 정지하면 고장으로 판단해 새 서버로 바꾼다. 점검하려고 멈출 때는 먼저 ASG의 프로세스 관리에서 `HEALTH CHECK`와 `REPLACE UNHEALTHY`를 중지하고, 끝나면 다시 켠다.

---

## 5. 확인 방법

| 볼 것 | 위치 |
|---|---|
| 서버 상태 | Load Balancer → Target Group → 대상 체크 → Target 상태 확인 |
| 서버 수 | Auto Scaling → Auto Scaling Group |
| 증설·축소 연결 | Cloud Insight → Configuration → Event Rule → 규칙 펼치기 |
| 증설·축소 조건 | Cloud Insight → Configuration → Template |
| 배포 결과 | SourceDeploy의 배포 로그, 맨 아래 `HEALTH_OK` |
| 서버에 붙은 ACG | Server → Network Interface → 서버 펼치기 |

```bash
# 로드밸런서를 거친 응답. 200이면 정상
curl -I http://<로드밸런서 주소>/api/health

# 서버 안에서 앱과 DB 연결 확인
sudo ss -tnlp | grep 9991
sudo ss -tnp | grep ':3306'
```

`/api/health`는 HEAD 전용이다. 브라우저처럼 GET으로 열면 404가 나오지만 고장이 아니다.

---

## 6. 롤백

ASG 쪽에 문제가 생기면 정지해 둔 고정 서버로 되돌린다.

1. 고정 서버를 시작한다.
2. SourceDeploy에서 고정 서버용 스테이지를 배포한다. 정지한 동안 새 코드가 반영되지 않았기 때문이다.
3. 사설 Target Group에 고정 서버를 추가하고 `UP`을 확인한다.
4. 파이프라인의 배포 대상을 고정 서버용 스테이지로 되돌린다.

이 절차를 처음부터 끝까지 실행해 보지는 않았다.

---

## 7. 진행 기록

| 날짜 | 한 일 |
|---|---|
| 12-22 | 새 서버에 Node 24 앱 첫 배포. 로그인과 PDF 확인, 로컬 Node 24에서 테스트 5,127개 통과 |
| 12-23 | init 스크립트에서 환경별 값 정리, 로그 수집 준비 |
| 12-24 | 새 DB로 데이터 복사. ASG 생성, 증설·축소 확인 후 Target Group을 지정해 ASG를 다시 생성 |
| 12-28 | WAF와 사설 로드밸런서 추가를 확인하고, 사설 Target Group에 연결한 ASG로 교체. 옛 ASG 삭제, 기존 서버의 앱 중지 |

---

## 8. 결과

### 확인한 것

| 항목 | 결과 |
|---|---|
| init 스크립트 | 부팅 후 2분 3초에 완료 |
| 기대 용량 1 → 2 | 요청부터 앱 배포 완료까지 약 3분 (17:20 → 17:23) |
| 새 서버 자동 배포 | 요청자가 Auto Scaling인 배포가 실행되고 성공 |
| 자동 축소 | 테스트용 3분 조건에서 2대 → 1대로 감소 |
| Target Group 자동 등록 | 새 ASG의 서버가 등록되고 `UP` |
| ASG 교체 (12-28) | 새 서버 `UP` 확인 뒤 옛 서버를 제외, 확인한 요청 모두 200 |
| 고정 서버 정지 후 | 로드밸런서 주소로 10번 요청해 모두 200 |

기대 용량 증설과 자동 축소는 Target Group이 없던 첫 번째 ASG에서 측정했다.

### 아직 확인하지 못한 것

- 사설 Target Group에 연결한 ASG를 2대로 늘렸을 때 자동 등록되고 `UP`이 되는지
- CPU 70% 이상일 때 실제로 서버가 늘어나는지
- 앞단에 WAF와 사설 로드밸런서가 늘어난 뒤에도 앱이 실제 접속 IP를 읽는지 (NestJS `trust proxy` 값)
- 배포 단계를 바꾼 파이프라인이 develop push 때 ASG 서버까지 배포하는지
- 증설된 서버가 Target Group에서 `UP`이 되기까지 걸리는 전체 시간

### 아직 하지 않은 것

- 서버가 죽었을 때 오는 알림. 기존 알림 규칙의 감시 대상에 새 Target Group이 없다. 새 Target Group을 만들면 알림 대상에도 넣어야 한다.
- init 스크립트의 PM2 cluster 설정과 SSH 공개키 등록

---

## 한 줄 정리

> 서버 바로 앞의 Target Group을 먼저 만들고 ASG를 생성할 때 연결한 다음, 배포 대상과 Event Rule 액션까지 같은 ASG를 가리키는지 확인한다.

---

## 관련 문서

- [Infra MOC](README.md)
- [프로세스 vs 스레드](../os/process-vs-thread.md)
