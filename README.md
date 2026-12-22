![코디세이 Linux 실습 4-3 · 1분 간격 서비스 관제](docs/cover.svg)

# 4-3 · 서비스 관제

**경고가 떠도 서비스는 살아 있을 수 있다.** `monitor.sh`는 일반 계정에서 매분 프로세스와 TCP 15034 리슨을 검사한다. 둘 다 통과하면 자원 사용량을 일반 로그에 한 줄 기록하고, 방화벽과 임계값 경고는 별도 파일에 남긴다.

<!-- codyssey:toc:start -->
[검증](#검증) · [상태별 실행 화면](#상태별-실행-화면) · [측정 기준](#측정-기준) · [실행 방법](#실행-방법) · [보너스 실험](#보너스-실험)
<!-- codyssey:toc:end -->

## 검증

| 상태 | 확인한 결과 | exit |
| --- | --- | ---: |
| [가동](evidence/session.txt#L14-L25) | PID 1008 · 포트 리슨 · 방화벽 활성 | **0** |
| [중지](evidence/session.txt#L26-L49) | PID·리슨 없음, 일반 로그 1행 유지 | **1** |
| [UFW](evidence/session.txt#L50-L75) | 비활성 경고 후 측정 계속, 시험 후 복구 | **0** |
| [부하](evidence/session.txt#L76-L103) | 1 vCPU에서 100.0% 측정 · 경고 파일 기록 | **0** |

**자동 실행 확인** · 12:48:11 UTC에 3행이던 일반 로그가 12:49:29에 4행으로 늘었다. 그 사이 수동 실행 없이 cron이 추가한 한 줄이다.

```text
[2026-12-17 12:49:04] PID:1320 CPU:72.6% MEM:52.8% DISK_USED:20%
```

[cron 등록과 행 수 대조](evidence/session.txt#L104-L123) · [설치부터 보존까지](docs/worklog.md) · [시험 후 서비스·방화벽·cron 복구](evidence/restored.txt)

## 상태별 실행 화면

12월 22일 Debian 13 실습 VM에서 다시 실행했다. 캡처는 실제 표준 출력·오류를 표시한 콘솔 뷰어다. 아래쪽에는 종료값과 캡처 시각이 있다. [12월 17일 최초 실행](evidence/session.txt)과 PID가 다르다.

### 정상 가동

PID 1147과 리슨이 모두 OK이고 방화벽이 켜져 있다. 추가 부하가 없어도 CPU와 메모리는 실습 임계값을 넘었다. [출력 원문](evidence/normal.txt)

![정상 가동. 프로세스와 포트 검사 통과, 자원 경고가 있어도 종료 0](evidence/normal.png)

### 앱 중지

프로세스와 포트가 모두 사라졌다. 경고 두 줄을 남기고 자원 수집 전에 종료했다. [출력 원문](evidence/stopped.txt)

![중지. 프로세스 없음과 포트 미리슨, 종료 1](evidence/stopped.png)

### 부하 경고

격리 VM에서 부하를 7초로 제한했다. PID 1147은 유지됐고 CPU는 100.0%까지 올랐다. [출력 원문](evidence/warning.txt)

![부하 시험. CPU 100.0%가 기준 20%를 초과해 경고, 종료 0](evidence/warning.png)

## 측정 기준

[대상 확인](bin/monitor.sh#L90-L109)에서 `pgrep`은 실행 계정과 전체 경로를 비교하고 `ss`는 리슨 여부를 따로 본다. 방화벽 비활성은 `firewall inactive`, 조회 권한이 없을 때는 `firewall status unavailable`로 구분한다.

| 지표 | 게스트 전체 측정 방식 | 경고 조건 |
| --- | --- | ---: |
| CPU | `/proc/stat` 1초 차분에서 idle·iowait 제외 | 20% 초과 |
| 메모리 | 전체에서 사용 가능한 메모리를 뺀 비율 | 10% 초과 |
| 디스크 | `df -P /`의 루트 파일시스템 사용률 | 80% 초과 |

경계값과 같으면 경고하지 않는다. 측정에 실패하면 `resource sample unavailable` 경고와 종료 1을 남긴다. [측정과 비교 코드](bin/monitor.sh#L110-L127)

## 실행 방법

4-2의 실습 계정·로그 경로와 아키텍처에 맞는 제공 앱이 필요하다. 저장소 루트에서 설치한다. 두 스크립트의 소유자는 `agent-dev:agent-core`, 모드는 `750`이다.

```bash
H=/home/agent-admin/agent-app
sudo install -d -o agent-dev -g agent-core -m 0750 "$H/bin"
sudo install -o agent-dev -g agent-core -m 0750 bin/monitor.sh bin/summary.sh "$H/bin/"
sudo -u agent-admin "$H/bin/monitor.sh"
sudo -u agent-admin "$H/bin/summary.sh"
```

[관제 스크립트](bin/monitor.sh)와 [통계 스크립트](bin/summary.sh)는 `agent-admin`으로 실행한다. 이 계정의 crontab에 아래 두 줄을 등록하고 `crontab -l`로 확인한다. 기존 작업은 유지한다.

```text
* * * * * /home/agent-admin/agent-app/bin/monitor.sh
12 0 * * * /home/agent-admin/agent-app/bin/monitor.sh --maintain
```

## 보너스 실험

**통계** · `summary.sh`는 일반 로그에서 형식이 맞는 행만 읽는다. [실제 표본 4개](evidence/session.txt#L124-L131)의 CPU 평균은 61.40%, 최대 100.0%, 최소 35.5%였다. 별도 시험에서는 관계없는 행을 제외하고 2개만 집계했다.

**보존** · 일반 로그와 경고 로그를 따로 관리한다. 다음 행을 쓰면 10 MiB를 초과할 때 회전하며 종류별로 현재 파일까지 최대 10개를 둔다. 매일 00:12에 `--maintain`으로 7일 지난 닫힌 로그는 압축하고 30일 지난 압축본은 정리한다.

[회전·압축 코드](bin/monitor.sh#L35-L84) · [8일·31일 표본과 통계 대조](evidence/retention.txt)

<details>
<summary>보너스 검증 기록 펼치기</summary>

<!-- codyssey:bonus:start -->
| 보너스 과제 | 구현과 실행 | 검증과 상태 |
| --- | --- | --- |
| `G-001` 통계와 보존 | 표본 요약 및 오래된 로그 정리 · summary.sh 및 monitor.sh --maintain · [summary.sh](bin/summary.sh) · [monitor.sh](bin/monitor.sh) | VERIFIED · 관제 스크립트 해시·상태별 로그·cron·파일 보존 시험 · R-012 VERIFIED · R-013 VERIFIED · `E-30c6af2f227a4e2ea66dc3cdcabe4c42` |
<!-- codyssey:bonus:end -->

</details>

---

[4-1 권한](https://github.com/xorua917/codyssey-linux-permissions)　·　[4-2 접속](https://github.com/xorua917/codyssey-linux-server-access)　·　**4-3 관제**　·　[4-4 장애](https://github.com/xorua917/codyssey-linux-incidents)
