# 🚑 문제 해결 · Troubleshooting

> 언어 / Language：[简体中文](Troubleshooting) · [繁體中文](Troubleshooting-TW) · [English](Troubleshooting-EN) · [日本語](Troubleshooting-JA) · **한국어**

증상으로 빠르게 찾고, 상세 런북으로 이동합니다.

---

## 1. 빠른 진단

| 증상 | 주요 원인 | 조치 |
| :--- | :--- | :--- |
| `docker login` 401 | 토큰/사용자명 불일치 | 토큰 소유자 확인. 스크립트는 `gh api user -q .login` 사용 |
| 로그에 `403 / 429` | GitHub API 속도 제한 | 다음 실행에서 자동 재시도. `batch_size` 낮추기 |
| `already exists` 반복 실패 | 구버전 불완전 Release | 새 검증이 삭제 후 재구성. 필요 시 히스토리 감사 |
| 소스가 동기화되지 않음 | 저장소 오류 or 읽기 권한 없음 | 1열과 토큰 권한 확인 |
| 이미지가 갱신되지 않음 | 레지스트리 경로 오류 or 태그 미변경 | 2열 확인. 비표준은 `latest` / `stable`로 폴백 |
| `archived_dead`에 보관됨 | 소스 404 + 공개 백업 없음 | 오판이면 아래 "복구" 수행 |

---

## 2. 상태 원장 필드

| 필드 | 의미 |
| :--- | :--- |
| `baseline_time` | 최초 생성 시각, 신규/히스토리 경계 |
| `synced_releases` | 검증·보관된 Release 태그 |
| `failed_releases` | 일시 실패 큐, 폴백에서 재시도 |
| `archived_dead` | 전網에서 소멸 확인된 릴리스 |
| `synced_images` | 이미지 태그 → `{digest, sync_time}` |
| `last_repo_push` | 마지막 성공 소스 `pushed_at` |
| `repo_dead` | 소스 404 마커(매 실행 재확인) |
| `history_completed` | 히스토리 전량 보관 여부 표시용 플래그 |

> 건너뛰기 판단에는 `synced_releases`와 `archived_dead`만 사용. `history_completed`는 표시용.

---

## 3. 히스토리 "가짜 성공" 무손실 감사

구버전이 불완전 Release를 완료로 기록했다고 의심될 때:

```bash
cp sync_state.json "sync_state.json.bak.$(date +%Y%m%d%H%M%S)"
jq 'with_entries(.value |= (
  .failed_releases = ((.failed_releases // []) + ((.synced_releases // []) | map({"tag": .}))) | unique_by(.tag)
  | .synced_releases = []
  | .history_completed = false
))' sync_state.json > tmp.json && mv tmp.json sync_state.json
```

- 완전한 릴리스: 즉시 통과 후 `synced_releases`로 복귀;
- 불완전: 자동 삭제 후 재구성;
- 소스 읽기 불가: 보수적으로 건너뜀(삭제·아카이브 안 함).

---

## 4. `archived_dead`에서 복구

```bash
jq 'with_entries(.value |= if (.archived_dead // []) | length > 0
  then .failed_releases = (((.failed_releases // []) + (.archived_dead | map({"tag": .tag}))) | unique_by(.tag))
       | .archived_dead = []
  else . end)' sync_state.json > tmp.json && mv tmp.json sync_state.json
```

---

## 5. 쿼터와 시간

| 제한 | 값 |
| :--- | :--- |
| REST API | ~5000회/시간(인증) |
| 메인 단계 | 18000s(5h) |
| 전역 레드라인 | 20400s(5h40m) |
| Job 상한 | 355분 |

부하 경감: `batch_size` 낮추기, 필요한 프로젝트만 감사, 대규모 히스토리를 여러 번에 나누기.

---

## 6. 심층 진단

- [문제 해결 및 운영(전체, 中文)](Troubleshooting-and-Maintenance)
- [원장 필드 상세](Troubleshooting-and-Maintenance#1-sync_statejson-字段详解)
- [자주 발생하는 장애](Troubleshooting-and-Maintenance#2-常见故障速查)
- [감사와 복구](Troubleshooting-and-Maintenance#3-历史假成功无损体检)
- [API 쿼터와 시간](Troubleshooting-and-Maintenance#4-api-配额与时间预算)

---

## 7. 내비게이션

- [🏠 Wiki 홈](Home-KO)
- [📘 도움말](Help-KO)
- [⚙️ 설정 가이드(中文)](Configuration-Guide)
- [🏗️ 아키텍처와 알고리즘(中文)](Architecture-and-Algorithms)
- [저장소 홈으로](../)
