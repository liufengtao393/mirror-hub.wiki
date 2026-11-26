<div align="center">

<h1>📘 MIRROR HUB 핵심 기술 매뉴얼</h1>
<p><strong>상태 머신 계약 • 동적 타임아웃 차단 • 바이너리 분할 • 404 전체 구조 프로토콜</strong></p>

<p>
  <a href="./Home">简体中文</a> &nbsp;•&nbsp;
  <a href="./Home-zh-TW">繁體中文</a> &nbsp;•&nbsp;
  <a href="./Home-en">English</a> &nbsp;•&nbsp;
  <a href="./Home-ja">日本語</a> &nbsp;•&nbsp;
  <b>한국어</b>
</p>

</div>

---

### 1. Release 수명 주기 상태 머신 (FSM)

루트 디렉터리의 `sync_state.json`을 통해 각 저장소의 유한 상태 머신(FSM)을 관리하여 멱등성을 보장합니다:

```mermaid
stateDiagram-v2
    [*] --> Pending: 상위 API 페이지네이션 스캔
    Pending --> Synced: 검증 통과 & 자산 업로드 성공
    Pending --> Failed: 네트워크 오류 / timeout(124) 차단
    Failed --> Synced: 구제 작업 3회 재시도 성공
    Failed --> Rescued: 상위 HTTP 404 -> 공개 미러 구조 성공
    Rescued --> Synced: 동기화 장부에 추가 기록
    Failed --> ArchivedDead: HTTP 404 확정 & 공개 백업 없음
    ArchivedDead --> [*]: 영구 건너뛰기 및 리소스 절약
    Synced --> [*]
```

---

### 2. 상태 장부 데이터 계약 (`sync_state.json` Schema)

```json
{
  "dify": {
    "gh_src": "dify-ai/dify",
    "docker_src": "langgenius/dify-api",
    "last_repo_push": "2026-11-26T04:00:00Z",
    "baseline_time": "2026-11-01T00:00:00Z",
    "history_completed": false,
    "synced_releases": ["v0.10.0", "v0.9.9"],
    "failed_releases": [
      { "tag": "v0.8.5", "pre": "false" }
    ],
    "archived_dead": [
      { "tag": "v0.1.0-alpha", "archived_at": "2026-11-26 04:12:00 UTC", "reason": "Confirmed HTTP 404 & no public mirror" }
    ],
    "synced_images": {
      "latest": { "digest": "sha256:9f86d08...", "sync_time": "2026-11-26 04:15:00 UTC" }
    }
  }
}
```

---

### 3. 3중 타임아웃 차단 수학 모델 (Circuit Breaker Model)

GitHub Actions의 단일 작업 `21600s`(6시간) 강제 종료 제한을 회피하기 위해 전역 단조 시계 `T_start = WORKFLOW_START_EPOCH`를 사용합니다:

1. **메인 루프 소프트 차단 (`T_main = 18000s` / 5.0h)**：
   **외부 저장소 루프**, **내부 릴리스 루프**, **Docker 태그 루프** 3곳에서 실시간으로 `T_now - T_start > 18000`을 검사하며, 도달 시 현재 진행 상황을 원자적으로 커밋하고 종료합니다.
2. **동적 전송 윈도우 (`REM_SEC`)**：
   고정 타임아웃 대신 남은 안전 예산 `REM_SEC = T_limit - (T_now - T_start)`을 동적으로 계산합니다. `timeout`(종료 코드 `124`)으로 중단되면 임시 폴더를 즉시 삭제하여 **불완전한 파일 업로드를 원천 차단**합니다.
3. **구제 작업 하드 라인 (`T_rescue = 20400s` / 5.67h)**：
   도달 시 모든 재시도를 즉시 중단하고 `git pull --rebase --autostash` 및 최종 푸시를 위해 `1200s`(20분)를 확보합니다.
