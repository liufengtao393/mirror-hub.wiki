# 📘 도움말 · Help Manual

> 언어 / Language：[简体中文](Help) · [繁體中文](Help-TW) · [English](Help-EN) · [日本語](Help-JA) · **한국어**

OmniMirror Hub 문서 개요입니다. "배포부터 숙달까지" 순서로 정리했습니다.

---

## 1. 빠른 시작

| 단계 | 내용 | 진입 |
| :--- | :--- | :--- |
| ① | `MIRROR_TOKEN` 생성 | [설정 가이드 §1(中文)](Configuration-Guide#1-访问凭证-mirror_token) |
| ② | `repos.txt` 작성 | [설정 가이드 §2(中文)](Configuration-Guide#2-repostxt-格式) |
| ③ | 워크플로 실행(크론 / 수동) | [빠른 시작](Home-KO) |

> 최소 구성: `repo`, `workflow`, `write:packages` 권한의 Secret과 4열 매니페스트.

---

## 2. 설정

- **토큰 권한** — Classic / Fine-grained 최소 권한;
- **매니페스트 4열** — `GitHub 소스 | 컨테이너 이미지 소스 | 대상 저장소 | 유지할 최근 태그 수`;
- **대표 시나리오** — 소스+이미지+Release, 이미지만, 소스만, Docker Hub 공식, 동일 프로젝트 분할 출력;
- **스케줄** — `batch_size`, 메인 단계 컷오프, 전역 레드라인.

자세히 → [설정 가이드(中文)](Configuration-Guide)

---

## 3. 아키텍처와 알고리즘

| 주제 | 요약 |
| :--- | :--- |
| 이중 트랙 | `baseline_time` 기준, 신규 무제한, 히스토리 `BATCH_SIZE` |
| 1.9GB 분할 | `split -b 1900M`, 복원 안내 자동 생성 |
| 검증 | `release_is_complete`가 분할 수 N 계산 |
| Anti-404 | 403/429 vs 404, 보관 자산 보호, 전網 구조 |
| 크로스 레지스트리 | 익명 Bearer Token + `/v2/.../tags/list` + imagetools |
| 복원력 | 동시성 락, `safe_jq`, 시간 컷오프, 키프얼라이브 |

자세히 → [아키텍처와 알고리즘(中文)](Architecture-and-Algorithms)

---

## 4. 고급

- **분할 복원** — `cat`(Linux/macOS) 또는 `copy /b`(Windows)로 병합;
- **상태 원장** — `baseline_time`, `synced_releases`, `failed_releases`, `archived_dead`, `synced_images`;
- **히스토리 감사** — `synced_releases`를 `failed_releases`로 되돌려 재검증;
- **컷오프** — 18000s 메인, 20400s 전역, 60일 키프얼라이브.

참조: [문제 해결](Troubleshooting-KO), [운영(中文)](Troubleshooting-and-Maintenance).

---

## 5. 내비게이션

- [🏠 Wiki 홈](Home-KO)
- [⚙️ 설정 가이드(中文)](Configuration-Guide)
- [🏗️ 아키텍처와 알고리즘(中文)](Architecture-and-Algorithms)
- [🚑 문제 해결](Troubleshooting-KO)
- [🛠️ 운영(中文)](Troubleshooting-and-Maintenance)
- [저장소 홈으로](../)
