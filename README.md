# 에이전트 리그 (Agent League) — Working Prototype

> **설치 없이 브라우저에서 AI Agent를 체험하고, 실제 체험을 완료한 사용자만 평가해 순위를 매기는 AI Agent 탐색·체험·검증 플랫폼**

- **개발 팀**: 팀 그로서리 (Team Grocery)
- **데모 시연 및 발표 영상 (YouTube)**: [https://youtu.be/0qVpNWpu1ig?si=FTLKPw9GtzGYOrPh](https://youtu.be/0qVpNWpu1ig?si=FTLKPw9GtzGYOrPh)
- **버전**: Working Prototype v1.0 (SSRD · SSAD · UI/UX v1.0 기반 구현)

---

## 1. 프로젝트 개요

AI Agent 시장은 빠르게 커지고 있지만, **사용자는 목적에 맞는 Agent를 찾고 설치 없이 비교·체험하기 어렵고**, **개발자는 실사용 피드백과 노출 채널을 확보하기 어려우며**, **투자자는 신뢰할 수 있는 성장 지표를 확인하기 어렵습니다.**

**에이전트 리그(Agent League)**는 이 세 참여자를 하나의 선순환 구조로 연결하는 웹 기반 플랫폼 프로토타입입니다.

1. **개발자**: REST API / 명세 파일(`agent-spec.json`) 등록 및 연결 검증 → 관리자 검수 승인 → 실행 통계·리뷰 피드백 확인
2. **사용자**: 설치 없이 브라우저에서 즉시 데모 실행 → 실행 완료(`done`) 세션에 한해 별점·3축 평가 작성
3. **랭킹·투자자**: 체험 완료 기반 베이지안 평균 + 완주율 + 최근성 보정 순위 산정(광고/스폰서 배제) 및 성장률 지표 탐색

---

## 2. 실행 방법 (Quick Start)

[`Working Prototype.html`](Working%20Prototype.html)은 별도의 빌드 도구나 서버 설치 없이 동작하는 **단일 파일(HTML/CSS/JS) 웹 프로토타입**입니다.

### 방법 1) 브라우저에서 바로 열기
1. 저장소를 클론하거나 `Working Prototype.html` 파일을 내려받습니다.
2. Chrome, Safari, Edge 등 최신 웹 브라우저에서 `Working Prototype.html`을 직접 엽니다.

### 방법 2) 로컬 정적 서버로 실행하기 (권장)
```bash
git clone https://github.com/suminbyun/final_project.git
cd final_project
python3 -m http.server 8000
```
브라우저에서 `http://localhost:8000/Working%20Prototype.html`로 접속합니다.

> **참고**:
> - 데모 실행 시 `window.claude` 런타임 역량(`sample`)이 연결된 환경에서는 실시간 스트리밍 응답을 호출하며, 일반 로컬 브라우저 환경에서는 끊김 없는 시연을 위해 각 Agent에 내장된 준비 응답(`scripted`)이 스트리밍 형태로 재생됩니다.
> - 체험 이력, 작성한 리뷰, 관심 목록, 신규 등록 Agent 등은 브라우저 `localStorage`(`agentleague.proto.v2`)에 저장되며, 화면 하단 푸터의 **초기 상태로 되돌리기**로 언제든 초기화할 수 있습니다.

---

## 3. 주요 구현 기능 (`Working Prototype.html`)

### 역할 전환 기반 시연 지원
초기 접속 시 시연 편의를 위해 `개발자(그로서리)` 계정으로 로그인되어 있으며, 상단 헤더의 역할 전환 버튼을 통해 **5가지 역할**을 즉시 전환하며 전체 플로우를 테스트할 수 있습니다.
- `비회원` / `일반 사용자` / `개발자` / `투자자·산업 관계자` / `관리자`

### 화면 및 핵심 기능

| 화면 (Route) | 주요 기능 |
| :--- | :--- |
| **홈 (`#/`)** | 시즌 종합 순위(Top 6), 시즌 누적 통계, 자연어 작업 검색, 신규·주목 레일(표본 20건 미만 분리 노출), 카테고리별 1위, 스폰서(AD) 영역(순위 미반영) |
| **Agent 탐색 (`#/explore`)** | 키워드 검색, 6개 카테고리 필터(`개발`, `업무 생산성`, `데이터·분석`, `법무·규정`, `고객 지원`, `연구·학술`), 정렬(관련도·점수, 평점, 평가 수, 최신 등록), `지금 실행 가능만` 필터 |
| **카테고리별 순위 (`#/standings`)** | `rank-v1.2` 산식 투명 공개, 카테고리별 순위표, 4주 전 대비 순위 변동 표시, 1위 Agent 점수 구성 분해 |
| **Agent 상세 (`#/agent/:id`)** | 상세 설명, 입력/출력 예시, 별점 분포 및 3축 평균(유용성·정확성·사용성), 리뷰 목록 및 신고, 안전·개인정보 고지, 버전 이력 |
| **데모 실행 (`#/demo/:id`)** | Agent별 동적 입력 폼, 예시 자동 채우기, 실행 제한 시간(`120초`) 타이머, 일일 체험 쿼터(`20세션`), 실행 상태 표시(`대기 → 큐 대기 중 → 실행 중 → 완료/실패`) |
| **검증된 평가 (`#/review/:id`)** | 데모를 완료(`done`)한 사용자만 접근 가능, 전체 별점(1~5) + 3축 평가(유용성·정확성·사용성) + 서술형 리뷰 |
| **내 활동 (`#/me`)** | 체험 이력, 관심 등록(즐겨찾기), 작성한 평가, 알림 확인 |
| **개발자 대시보드 (`#/dev`)** | 최근 28일 일별 실행 추이 차트, 항목별 평균, 개선 필요 피드백(3.5 미만), Agent별 성과 테이블 |
| **내 Agent 관리 (`#/dev/agents`)** | 게시 상태 흐름(`Draft → Submitted → In Review → Approved / Rejected / Suspended`), 검수 결과 및 버전 이력 관리, 새 버전 등록 |
| **Agent 등록 (`#/dev/new`)** | 4단계 등록 마법사, `agent-spec.json` 명세 파일 업로드 자동 파싱 및 양식 다운로드, 연결 확인 시뮬레이션(HTTPS 필수, 사설/루프백 IP SSRF 차단 검증, 인증 정보 확인) |
| **프로젝트 발굴 (`#/invest`)** | *(투자자·산업 관계자 전용)* 4주 전 대비 평가 수 증가율 기반 성장률 상위 Agent 및 개발자 공개 프로필 조회 |
| **시상 프로그램 (`#/awards`)** | 연 2회 심사 기준(사용자 평가 40% + 심사위원 평가 40% + 성장 지표 20%), 일정, 후보 현황 |
| **관리자 콘솔 (`#/admin`)** | *(관리자 전용)* 검수 대기열 승인/반려(보안/SSRF 자동 점검 플래그 포함), 신고·어뷰징 검토(유지/숨김/집계 제외), 14일 실행 현황 및 운영 지표 |
| **사용성 테스트·피드백 (`#/feedback`, `#/feedback/admin`)** | 플로팅 과제 패널(T1~T5), SUS 10문항 자동 점수 계산, 핵심 가치 평가, NPS, 응답 코드(`AL1-...`) 내보내기/가져오기 및 CSV 다운로드 |

---

## 4. 랭킹 산정 로직 (`rank-v1.2`)

어뷰징과 광고 개입을 차단하고 실제 사용 경험 기반의 신뢰할 수 있는 순위를 제공하기 위해 다음 산식을 적용합니다.

$$\text{점수} = \text{베이즈 평균} \times \text{완주율 보정} \times \text{최근성 보정}$$

- **베이즈 평균**: $\dfrac{C \cdot m + \sum \text{평가}_i \cdot w_i}{C + \sum w_i}$  (사전 평균 $m = 3.5$, 사전 가중 표본 $C = 20$, 반감기 $60$일 시간 감쇠 $w_i = 0.5^{\text{경과일}/60}$)
- **완주율 보정**: $0.7 + 0.3 \times \left(\dfrac{\text{완주}}{\text{시작}}\right)$
- **최근성 보정**: $0.85 + 0.15 \times (\text{최근 30일 평가 비중})$
- **최소 표본 기준**: 유효 평가 **20건 미만** Agent는 순위에 포함하지 않고 **신규·주목** 영역에 별도 노출합니다.
- **신뢰성 원칙**: 스폰서(AD) 노출은 순위 점수에 반영되지 않으며, 미완주/어뷰징 의심 평가는 가중치 `0`으로 집계에서 제외됩니다.

---

## 5. 저장소 구성 (Repository Structure)

```text
.
├── README.md                 # 프로젝트 및 프로토타입 안내 문서
└── Working Prototype.html    # 에이전트 리그 최종 Working Prototype (단일 HTML 앱)
```

---

## 6. 부록 (TIPS 과제 제안서 Appendix 링크)

- **발표 및 데모 시연 영상 (YouTube)**: [https://youtu.be/0qVpNWpu1ig?si=FTLKPw9GtzGYOrPh](https://youtu.be/0qVpNWpu1ig?si=FTLKPw9GtzGYOrPh)
- **소스코드 저장소 (GitHub)**: [https://github.com/suminbyun/final_project](https://github.com/suminbyun/final_project)
