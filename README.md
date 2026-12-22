# 4-3 · 1분 간격 서비스 관제

`monitor.sh`는 일반 계정에서 서비스 프로세스와 리슨 포트를 확인하고, 자원 사용률 한 줄을 기록한다. 앱이 멈추면 오류로 끝내고 방화벽 비활성이나 임계 초과는 경고 로그로 남긴다.

## 검증

- [관제 스크립트](bin/monitor.sh) · [통계 요약 스크립트](bin/summary.sh)
- [설치·실행·임계값과 검증 결과](docs/worklog.md)
- [운영 상태별 콘솔 원문](evidence/session.txt) · [보존 정책 실측](evidence/retention.txt)
- [장애 시험 후 일반 앱·cron·방화벽 복구 및 설치 파일 해시](evidence/restored.txt)

## 상태별 실행 화면

2026-12-22 UTC에 Debian 13 실습 VM에서 다시 실행했다. 명령의 표준 출력과 오류를 실시간으로 표시한 콘솔 뷰어를 캡처했다. 아래쪽 시각은 캡처 시각이고 종료값은 관제 명령의 결과다. [최초 시험](evidence/session.txt)과 PID가 다르다.

### 정상 가동 · [출력](evidence/normal.txt)

프로세스 1147과 TCP 15034가 모두 OK이고 방화벽이 활성 상태다. **종료 0은 서비스가 가동 중이라는 뜻이다.** 별도 부하를 주지 않아도 이 VM에서는 CPU와 메모리가 임계값을 넘었다.

![정상 가동 시 PID와 LISTEN 성공 및 자원 경고](evidence/normal.png)

### 중지 · [출력](evidence/stopped.txt)

앱이 중지된 상태에서는 프로세스와 포트가 모두 없어 종료 1이다. 자원 측정 전에 끝나 일반 로그에 허위 표본을 추가하지 않는다.

![프로세스 없음과 포트 미리슨, 종료 1](evidence/stopped.png)

### 경고 · [출력](evidence/warning.txt)

같은 프로세스가 가동 중인 1 vCPU 환경에 7초 한정 부하를 주자 CPU가 100.0%까지 올랐다. 경고가 출력됐고 서비스 검사는 계속 통과했다.

![CPU 사용률 100%와 메모리 경고, 종료 0](evidence/warning.png)

## 실행 방법

4-2 실습 환경과 해당 아키텍처의 제공 앱이 필요하다. 다음 명령은 이 폴더에서 실행한다.

```bash
H=/home/agent-admin/agent-app
sudo install -d -o agent-dev -g agent-core -m 0750 "$H/bin"
sudo install -o agent-dev -g agent-core -m 0750 bin/monitor.sh bin/summary.sh "$H/bin/"
sudo -u agent-admin "$H/bin/monitor.sh"
sudo -u agent-admin "$H/bin/summary.sh"
sudo -u agent-admin "$H/bin/monitor.sh" --maintain
```

계정 이름과 전체 실행 경로로 `pgrep`을 제한해 15자 이름 잘림과 검사 명령의 오검출을 피했다. `ss`는 지정 포트의 TCP 리슨 소켓을 직접 읽는다. 두 확인을 모두 통과한 실행만 정상 로그에 더한다.

## 보너스 · 통계와 보존

<!-- G-001 -->
`summary.sh`는 유효한 표본의 평균·최대·최소·개수를 계산한다. `monitor.sh --maintain`은 닫힌 로그의 압축과 보존 기간을 관리한다. [계산값과 압축·정리 결과](evidence/retention.txt)
