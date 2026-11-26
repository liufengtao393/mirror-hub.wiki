<p align="center">
  <a href="./Home">🇨🇳 简体中文</a> | <a href="./Home-TW">🇹🇼 繁體中文</a> | <a href="./Home-EN">🇺🇸 English</a> | <a href="./Home-JA">🇯🇵 日本語</a> | <b>🇰🇷 한국어</b>
</p>

# 📖 OmniMirror Sync Engine 공식 기술 Wiki

**OmniMirror Sync Engine** 지식 베이스에 오신 것을 환영합니다! 본 Wiki는 자동화 미러링 및 재해 복구 시스템의 내부 워크플로우, 토큰 보안 설정, 상태 머신 데이터 구조 및 자가 치유 메커니즘을 상세히 기록합니다.

---

## 🏗️ 시스템 실행 전체 수명 주기 아키텍처

GitHub Actions 스케줄링 엔진이 시작될 때마다 다음 **4단계** 폐쇄 루프를 엄격하게 실행합니다：

```text
[1. 초기화 단계]     ──> repos.txt 매니페스트 로드 & sync_state.json 원장 파싱
       │
[2. 듀얼 트랙 루프]  ──> 소스/Wiki를 pushed_at 차분으로 온디맨드 복제
       │               ├── 기준 시간【이후】신규 Release ──> 할당량 소모 없이 무조건 즉시 추적
       │               ├── 기준 시간【이전】과거 Release ──> BATCH_SIZE 단위로 점진적 보완
       │               └── Docker 이미지 ──> SHA256 Digest 지문 대조 후 변경 시에만 푸시
       │
[3. 서킷 브레이커]   ──> 프로젝트별 원자적 커밋 저장 / 5시간 20분 도달 시 우아한 정지
       │
[4. 최종 폴백 구간]  ──> 실패 대기열 3회 재시도 ──> HTTP 404 확인 시 전체 네트워크 구조 발동
```

---

## 🚀 빠른 탐색 가이드

* 👉 **1단계**：[Token 권한 및 키 설정](./Token-Setup)에서 `MIRROR_TOKEN` 권한이 완전한지 확인합니다(저장소 자동 생성, Wiki 동기화 및 GHCR 푸시에 필수).
* 👉 **2단계**：[상태 원장 및 404 구조 메커니즘](./Ledger-and-Rescue)에서 `sync_state.json` 진행률 감사 방법을 확인합니다.
* 👉 **3단계**：문제가 발생하면 [자주 발생하는 오류 및 해결 가이드](./Troubleshooting)를 참조하세요.
