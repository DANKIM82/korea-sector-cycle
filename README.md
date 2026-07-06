# Korea Sector Cycle Map

한국 주요 섹터의 **경기 사이클 위치**를 한 장에 시각화한 단일 파일 HTML 대시보드입니다.
각 섹터를 사이클 곡선 위에 배치하고, 노드를 클릭하면 **4축 판별표**와 **롱/숏 페어 아이디어**를 함께 보여줍니다.

### ▶ [바로 보기 (Live Demo)](https://htmlpreview.github.io/?https://github.com/DANKIM82/korea-sector-cycle/blob/main/korea_sector_cycle_map.html)

> 위 링크를 클릭하면 렌더링된 대시보드를 브라우저에서 바로 확인할 수 있습니다.
> (`htmlpreview.github.io` 경유 · 설치 불필요)

> 기준 시점: **2026년 7월** · 분기 갱신

## 개요

헤지펀드/에쿼티 리서치 관점에서 "지금 각 섹터가 사이클의 어디에 있는가"를 빠르게 훑기 위한 도구입니다.
사이클을 **초기 상승 → 상승 지속 → 후기·피크 → 하강** 4국면으로 나누고, 섹터별로 아래 프레임에 따라 위치를 판별합니다.

```
판별 프레임: 재고 → 가격 → capex·가동률 → 마진·실적 → 페어
```

## 주요 기능

- **사이클 곡선 지도** — 한국 주요 섹터를 하나의 사이클 곡선 위 노드로 표현
- **4축 판별표** — 노드 클릭 시 재고 / 가격 / capex·가동률 / 마진·실적을 `양호 · 주의 · 악화`로 판정
- **롱/숏 페어 오버레이** — 같은 섹터 내부 양극화(롱 다리 / 숏 다리)와 페어 아이디어 표시
- **구조적 vs 순환적 구분** — 사이클 복귀를 전제할 수 없는 구조적 하강 섹터를 별도 표기
- **반전 시그널** — 각 섹터의 상방/하방 트리거 정리
- **의존성 제로** — 외부 라이브러리·웹폰트·빌드 없이 브라우저에서 바로 실행

## 커버 섹터 (9개)

| 섹터 | 사이클 위치 | 유형 |
| --- | --- | --- |
| 반도체 (메모리·HBM) | 상승 지속 후반 | 순환 |
| 전력기기·전선 | 상승 지속 (공급 병목으로 피크 지연) | 순환 |
| 조선 | 상승 지속 초입 | 순환 |
| 배터리 — ESS | 초기 상승 | 순환 |
| 배터리 — EV | 저점권 (방향 미확정) | 순환 |
| 화장품 — 인디·수출다변화 | 초기 상승 | 순환 |
| 화장품 — 레거시 대기업 | 구조적 하강 | 구조적 |
| 은행 | 초기 상승 (밸류업) | 순환 |
| K팝 | 후기·피크 (방향 미확정) | 순환 |

## 사용법

별도 설치나 서버가 필요 없습니다.

**① 온라인에서 바로 보기** — [▶ 바로 보기 (Live Demo)](https://htmlpreview.github.io/?https://github.com/DANKIM82/korea-sector-cycle/blob/main/korea_sector_cycle_map.html)

**② 로컬에서 열기** — 저장소를 클론한 뒤 파일을 브라우저에서 열기만 하면 됩니다.

```bash
# 저장소 클론
git clone https://github.com/DANKIM82/korea-sector-cycle.git
cd korea-sector-cycle

# 브라우저에서 열기 (예시)
start korea_sector_cycle_map.html   # Windows
open korea_sector_cycle_map.html    # macOS
```

> **더 깔끔한 URL을 원하면 — GitHub Pages**
> 저장소 `Settings → Pages → Branch: main / root` 로 설정하면
> `https://dankim82.github.io/korea-sector-cycle/korea_sector_cycle_map.html` 에서 바로 렌더링됩니다.

## 데이터 갱신

모든 데이터는 렌더링 로직과 완전히 분리된 `SECTOR_DATA` 상수 하나에 모여 있습니다.
분기 갱신 시 HTML 내부의 이 블록만 교체하면 됩니다.

```js
const SECTOR_DATA = {
  asOf: "2026-07",
  zones:   [ /* 사이클 4국면 정의 */ ],
  sectors: [ /* 섹터별 판별표·페어 아이디어 */ ]
};
```

데이터 스키마:

| 필드 | 값 |
| --- | --- |
| `axes.status` | `good` \| `watch` \| `bad` |
| `direction` | `forward` \| `down` \| `uncertain` |
| `type` | `cyclical` \| `structural` |
| `pairRole` | `long` \| `short` \| `neutral` |

## 주의 / 면책

- **반도체(semis)** 콘텐츠는 스펙 제공값을 그대로 반영했으나, **그 외 8개 섹터는 각 섹터 다이내믹스 기반 초안**입니다. 실제 치트시트 수치로 `SECTOR_DATA` 블록을 덮어써서 사용하세요.
- 본 자료는 정보 제공 목적이며 투자 권유나 매매 신호가 아닙니다.

## 기술 스택

순수 **HTML / CSS / JavaScript** 단일 파일. 프레임워크·번들러·외부 의존성 없음.
