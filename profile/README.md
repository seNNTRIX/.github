<img src="https://raw.githubusercontent.com/seNNTRIX/.github/main/assets/sentrix-mark.png" alt="SentriX X logo" width="112" height="112">

# SentriX

### 쿠버네티스 MSA 환경의 관측성 기반 장애 탐지 및 RCA 시스템

SentriX는 마이크로서비스 장애가 발생했을 때 **어느 서비스 또는 호출 경로부터 확인해야 하는지** 제시하는 DevOps·SRE용 관측 시스템입니다. 메트릭·로그·트레이스를 같은 시간 구간으로 묶어 이상을 탐지하고, 원인 후보와 판단에 사용한 관측값을 대시보드에 보여줍니다.

[시스템 아키텍처](https://github.com/seNNTRIX/.github/blob/main/docs/architecture.md) · [평가 및 장애 주입 결과](https://github.com/seNNTRIX/.github/blob/main/docs/validation.md) · [대시보드 구현](https://github.com/seNNTRIX/sentrix-dashboard/tree/feat/backend-integration)

![이메일 서비스 Pod 중단: 첫 경보의 원인 후보와 가용 복제본 변화](https://raw.githubusercontent.com/seNNTRIX/.github/main/assets/incident-pod.png)

*실제 장애 주입 후 저장된 첫 경보 화면입니다. emailservice의 가용 Pod가 0개가 된 관측 근거와 복구 구간을 확인합니다.*

## 해결하려는 문제

하나의 요청이 여러 서비스를 거치면, 원인 서비스가 아닌 호출자에서도 지연과 오류가 나타납니다. 오류가 가장 많은 서비스를 원인으로 단정하기 어렵고, CPU·로그·트레이스를 각각 조회하는 동안 같은 시점의 증거를 놓치기 쉽습니다.

SentriX는 서비스별 평소 상태와 현재 상태를 비교합니다. 환경 전체의 이상 여부를 먼저 판단한 뒤 가용성·CPU·호출 경로의 변화를 확인해 분석 대상을 정합니다. 운영자는 후보 순위에서 해당 지표, 트레이스, 로그로 이동하며 결과를 검토합니다.

## 구현한 기능

| 기능 | 운영자가 확인하는 내용 |
|---|---|
| 환경 모니터링 | 서비스별 요청량·오류율·지연, 자원 사용량, 환경 이상점수와 장애 구간 |
| 원인 분석 | 모델 서버가 선택한 후보 유형, 순위, 점수 산정 방식과 실제 근거 지표 |
| 서비스 맵 | 서비스 간 호출 방향과 연결 관계, 선택한 서비스의 관측값 |
| 장애 이력 | 첫 경보의 원인 후보 보존, 이후 분석 시점 비교, 복구 후 자동 종료 |
| 로그·트레이스 탐색 | 서비스와 시간 범위 선택, 로그 검색, 요청별 span waterfall |
| 로그 의미 공간 | 전처리한 로그의 임베딩 분포와 평소에 없던 문장 확인 |
| 장애 실험실 | 실제 CPU·Pod·네트워크 장애 주입, 적용·탐지·해제 상태 확인 |

## 전체 구조

```mermaid
flowchart LR
  subgraph K[관측 대상 Kubernetes]
    Apps[마이크로서비스]
    Collector[OpenTelemetry Collector]
    Apps --> Collector
  end
  Collector --> P[Prometheus]
  Collector --> L[Loki]
  Collector --> T[Tempo]
  K -->|클러스터 및 컨테이너 지표| P
  P & L & T --> Core[Spring Boot API]
  P & L & T --> Model[FastAPI 분석 서버]
  Features[공통 특징 계산] --> Model
  ML[학습 및 고정 모델] --> Model
  Core -->|분석 작업| Model
  Model -->|판정과 후보 및 근거| Core
  Core <--> DB[(MySQL)]
  Core --> UI[React 대시보드]
```

OpenTelemetry·Prometheus·Loki·Tempo는 수집과 저장을 담당합니다. 팀이 구현한 범위는 데이터 정규화와 특징 계산, 탐지·원인 순위 모델, 분석 API와 장애 수명주기, 운영 화면 및 주입 검증 도구입니다. Online Boutique는 이를 시험하는 마이크로서비스 애플리케이션입니다.

## 분석 방식

- **이상 탐지:** LightGBM이 환경 집계 특징 58개로 점수를 계산합니다. 보정한 임계값과 연속 구간 조건을 사용하며, 운영 버전은 가용성 저하 등 실제 증상도 확인합니다. 조회 실패나 표본 부족은 정상으로 처리하지 않고 판정을 보류합니다.
- **서비스 내부 원인:** Random Forest가 서비스별 정상 기준선 대비 변화 특징 18개를 평가합니다. 가용 Pod 상실이나 명확한 CPU 포화가 확인된 서비스는 먼저 확인하도록 근거를 남깁니다. 따라서 표시 순위가 RF 점수 내림차순과 항상 같지는 않습니다.
- **호출 경로 원인:** 호출자와 수신자의 같은 호출을 비교해 수신 처리 외 구간의 지연 증가를 확인합니다. 경로 순위는 관측 규칙과 통계 점수로 계산합니다. 서비스 모델 점수와 합쳐 하나의 확률로 해석하지 않습니다.
- **로그 의미 분석:** 변동값을 정리한 로그를 MiniLM으로 임베딩하고 정상 기준 로그와 비교합니다. 이상 경보의 맥락을 조사하는 보조 수단이며, 임베딩 위치만으로 장애를 확정하지 않습니다.

모델은 모든 장애명을 자동 분류하거나 복구 명령을 실행하지 않습니다. 장애 실험실의 주입 대상도 원인 순위를 정하는 입력으로 사용하지 않습니다.

## 검증 결과

| 검증 | 조건 | 결과 |
|---|---|---|
| 원인 서비스 순위 | RCAEval RE2-OB 90건, 원인 서비스 holdout | RF 상대 변화 특징 Avg@5 **0.958**, 원본 관측값 RF **0.844** |
| 환경 이상 탐지 | 같은 공개 데이터, 반복 회차 3-fold | LightGBM AUROC **0.996** |
| 실제 장애 주입 | 2026-11-24, 단일 k3s 환경, 최종 운영 버전 | CPU·Pod·손실·지연 6회 모두 첫 경보에서 주입 위치 1위 |
| 탐지부터 복구까지 | 위 6회와 트래픽 급증 1회 | 7회 모두 경보 발생 및 복구 후 장애 기록 자동 종료 |

공개 데이터는 방법 선택에도 사용했습니다. 위 교차검증 점수는 새 환경에서의 성능 보장이 아닙니다. 실제 주입 결과도 제한된 7회 검증이며, 장기 오탐률·다중 클러스터 성능은 별도 검증이 필요합니다. [평가 조건, 실패 사례와 근거 보기](https://github.com/seNNTRIX/.github/blob/main/docs/validation.md)

## 저장소 안내

| 저장소 | 역할 | 먼저 볼 내용 |
|---|---|---|
| [sentrix-dashboard](https://github.com/seNNTRIX/sentrix-dashboard) | React 운영 화면 | 완성본은 `feat/backend-integration` 브랜치 |
| [sentrix-core](https://github.com/seNNTRIX/sentrix-core) | Java API·분석 작업·장애 이력 | 관측 API와 분석 결과 저장 |
| [sentrix-model-server](https://github.com/seNNTRIX/sentrix-model-server) | FastAPI 온라인 추론 | 입력 품질 검사와 원인 분석 분기 |
| [sentrix-features](https://github.com/seNNTRIX/sentrix-features) | 공통 특징 계산 | 학습 계산과 온라인 계산의 동등성 |
| [sentrix-ml](https://github.com/seNNTRIX/sentrix-ml) | 모델 학습·평가 | 고정 모델, 데이터 분할, 비교 실험 |
| [sentrix-collection](https://github.com/seNNTRIX/sentrix-collection) | 수집 환경·장애 주입 | Linux 설치, 대조 실험, 전시 도구 |

## 실행과 열람

코드를 검토할 때는 **대시보드 → Core → 모델 서버 → 특징 계산·ML** 순서로 읽으면 요청이 처리되는 흐름을 따라갈 수 있습니다. 실행할 때는 수집 환경과 저장소를 먼저 준비하고 MySQL·모델 서버·Core·대시보드를 연결합니다. 각 README에 전제 조건과 실행 명령을 적었습니다.

상시 공개 데모는 운영하지 않습니다. 전시 서버는 종료했으며, 원본 디자인을 배포한 Vercel 화면과 실시간 수집을 연결한 전시 구현은 구분해야 합니다. 현재 특징 스키마와 서비스 식별은 시험 환경에 맞춰져 있어 다른 MSA에 적용하려면 매핑·정상 기준선·모델 검증이 필요합니다.

충북대학교 소프트웨어학과 졸업작품 · 2026
