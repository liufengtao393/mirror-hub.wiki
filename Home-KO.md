# 🏠 OmniMirror Hub · Wiki 홈

> 완전 자동 · 고장 복원력 · 이어받기 가능한 오픈소스 자산 재해 복구 및 다중 소스 미러 제어 엔진

> 언어 / Language：[简体中文](Home) · [繁體中文](Home-TW) · [English](Home-EN) · [日本語](Home-JA) · **한국어**

OmniMirror Hub는 GitHub Actions에서 동작하는 **전량 점진형 재해 복구 제어 시스템**입니다. 업스트림 저장소의 **소스 코드, Wiki, 전체 Release 바이너리, 멀티 아키텍처 컨테이너 이미지**를 지속적으로 미러에 축적하고, 업스트림 삭제·첨부 정리·용량 초과·이미지 풀 제한에 대해 자동 폴백과 전網 구조를 제공합니다.

---

## 시스템 전체 구조

```mermaid
flowchart TD
    A["트리거: 크론 / 수동 / 매니페스트 변경"] --> B["repos.txt + sync_state.json"]
    B --> C{"전역 동시성 락"}
    C --> D["소스 & Wiki<br/>clone + push 이중 성공 게이트"]
    C --> E["Release<br/>기준 분할 · 1.9GB 분할 · 검증"]
    C --> F["컨테이너 이미지<br/>token · tags/list · imagetools"]
    E --> G["폴백<br/>404 구조 / 아카이브"]
    D --> H["safe_jq 원장 + 커밋"]
    E --> H
    F --> H
    G --> H
```

---

## 6가지 핵심 기능

| # | 기능 | 구현 |
| :--- | :--- | :--- |
| 1 | **이중 트랙 스케줄링** | `baseline_time` 기준. 신규는 무제한, 히스토리는 `BATCH_SIZE` |
| 2 | **1.9GB 분할** | `split -b 1900M -d -a 3` 및 `cat` / `copy /b` 복원 안내 |
| 3 | **수학적 검증** | `release_is_complete`가 자산명 + 크기로 분할 수 N 계산 |
| 4 | **Anti-404** | 403/429와 404 구분. 보관 자산 보호. 전網 구조 |
| 5 | **크로스 레지스트리** | 익명 Bearer Token + `/v2/.../tags/list` + Buildx Imagetools |
| 6 | **엔지니어링 복원력** | 동시성 락, `safe_jq`, 5h 컷오프, 5h40m 레드라인, 키프얼라이브 |

---

## 상태 원장

각 프로젝트는 `sync_state.json`에서 독립적인 수명 주기를 유지합니다:

- `baseline_time` — 최초 생성 시각, 신규/히스토리 경계
- `synced_releases` — 검증·보관된 Release 태그
- `failed_releases` — 일시 실패 큐, 폴백에서 재시도
- `archived_dead` — 전網에서 소멸 확인된 릴리스
- `synced_images` — 이미지 태그 → `{digest, sync_time}`

자세한 내용 → [문제 해결 및 운영(中文)](Troubleshooting-and-Maintenance)

---

## 문서

| 문서 | 내용 |
| :--- | :--- |
| [📘 도움말](Help-KO) | 빠른 시작과 색인 |
| [⚙️ 설정 가이드(中文)](Configuration-Guide) | `repos.txt`, 토큰 권한, 스케줄 |
| [🏗️ 아키텍처와 알고리즘(中文)](Architecture-and-Algorithms) | 이중 트랙, 분할 계산, Anti-404 |
| [🚑 문제 해결](Troubleshooting-KO) | 진단과 복구 |

---

## 설계 철학

1. **진행을 잃지 않는다** — 상태는 원자적으로 저장·커밋되며 어떤 중단도 이어받기 가능.
2. **오판하지 않는다** — 완료 = 자산명 수준 검증, 단순 존재 확인이 아님.
3. **잘못 삭제하지 않는다** — 보관 자산은 보호, 재구성 가능한 불완전 Release만 삭제.
4. **통제 불능이 되지 않는다** — 동시성 락, 시간 컷오프, 쿼터 고려.
