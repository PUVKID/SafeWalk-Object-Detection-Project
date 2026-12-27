<!-- ky-reader:start -->
<a name="safewalk-project"></a>
<p><a href="https://puvkid.github.io/PUVKID/?lang=ko#project=SafeWalk-Object-Detection-Project"><img alt="PUVKID" src="https://raw.githubusercontent.com/PUVKID/PUVKID/main/assets/pages-style/v1/logo.svg" width="38" /></a></p>
<h1 id="project-title">보행환경 객체 검출</h1>

<!-- portfolio-doc-nav:start -->

[한국어](README.md) · [English](en/README.md) · [포트폴리오에서 보기 ↗](https://puvkid.github.io/PUVKID/?lang=ko#project=SafeWalk-Object-Detection-Project&view=doc)

**읽기 수준** · [1 입문](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md) · [2 초급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md) · [3 중급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md) · [4 고급](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md) · [5 전문가](docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)

<!-- portfolio-doc-nav:end -->
<p>보행환경 데이터를 통합해 도로 위 8개 객체 유형을 탐지합니다.</p>
<p><a href="https://puvkid.github.io/PUVKID/?lang=ko#project=SafeWalk-Object-Detection-Project">포트폴리오에서 보기 ↗</a> &nbsp;·&nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=SafeWalk-Object-Detection-Project&amp;view=rounds">전체 차수</a> &nbsp;·&nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=SafeWalk-Object-Detection-Project&amp;view=docs">문서</a> &nbsp;·&nbsp; <a href="README.md">한국어</a> &nbsp;·&nbsp; <a href="en/README.md">English</a></p>
<p><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PUVKID/PUVKID/main/assets/pages-style/v1/SafeWalk-Object-Detection-Project-dark.svg" /><img alt="보행환경 데이터 수집 → 라벨을 8종으로 통합 → 훈련·검증·시험 분리 → YOLO 객체 탐지 → 탐지 성능 평가" src="https://raw.githubusercontent.com/PUVKID/PUVKID/main/assets/pages-style/v1/SafeWalk-Object-Detection-Project-light.svg" width="540" /></picture></p>
<p>보행환경 데이터 수집 → 라벨을 8종으로 통합 → 훈련·검증·시험 분리 → YOLO 객체 탐지 → 탐지 성능 평가</p>
<p><strong>읽기 수준</strong> &nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md">1 입문</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md">2 초급</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md">3 중급</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md">4 고급</a> &nbsp;·&nbsp; <a href="docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md">5 전문가</a></p>
<!-- ky-reader:end -->

<a name="-safewalk-project"></a>

여러 데이터셋을 통합해 보행 환경의 8개 클래스를 탐지합니다.

<!-- project-levels:start -->

## 읽는 수준 선택

| 수준 | 이 안내에서 읽을 내용 |
| :--- | :--- |
| **[레벨 1 · 입문](docs/읽기안내/레벨1.md)** | 보행 장면에 검출 상자가 무엇을 표시하는지 살펴봅니다. |
| **[레벨 2 · 초급](docs/읽기안내/레벨2.md)** | 검출 상자의 위치와 클래스가 예측 결과를 어떻게 설명하는지 봅니다. |
| **[레벨 3 · 중급](docs/읽기안내/레벨3.md)** | 평가하기 전에 클래스 번호가 최종 클래스 목록과 맞는지 확인합니다. |
| **[레벨 4 · 고급](docs/읽기안내/레벨4.md)** | 작거나 가려진 물체의 검출을 별도로 확인합니다. |
| **[레벨 5 · 전문가](docs/읽기안내/레벨5.md)** | 인접 프레임이 시험 결과를 부풀릴 수 있는지 데이터 분할을 검토합니다. |
<!-- project-levels:end -->

**기술 분류:** 컴퓨터 비전 › 딥 러닝 객체 검출 › 다중 데이터셋·8 클래스 통합

`Python`
`YOLO`
`Jupyter`

[빠른 시작](#quick-start) · [저장소 구성](#repository-structure) · [클래스 구성](#data-settings)

[핵심 구성](#input-processing-output)

<a name="implementation-details"></a>

<a name="-노트북-셀과-실험-기록의-연결"></a>

## 노트북 셀과 실험 기록의 연결

데이터 다운로드→원본 클래스명/ID 매핑→YOLO bbox 병합→분할→클래스별 학습→시작 모델 선택→전체 미세조정→평가/추론/내보내기의 순서입니다.

기본 노트북은 이 흐름의 구현이고 pbl2-main은 설정 YAML·실행 노트북·에폭 CSV를 묶은 실험 자료입니다. 같은 파일명이라도 이전 도커 버전과 현재 노트북을 구분합니다.

클래스는 bicycle·kickboard·bollard·car·motorcycle·stairs·crosswalk·people입니다. bbox 5 항목만 사용하고 세그멘테이션 줄을 제외합니다.

원본 데이터의 train/valid/test를 합쳐 다시 나누며, 내용 중복 탐지 없이 이름 매핑이 전부 불일치하면 정렬 ID fallback을 적용하므로 매핑 출력과 원본 분포를 확인해야 합니다.

볼라드와 횡단보도 각각에서 해당 클래스가 표시된 이미지 수의 15%를 내림해 최대 100장까지 시험용으로 먼저 뽑습니다. 두 클래스에서 같은 이미지가 뽑히면 한 번만 넣습니다. 나머지 이미지 수의 74%와 21%를 각각 내림해 학습과 검증에 배정하고, 남는 이미지는 시험에 넣습니다.

Phase 1은 전체 시험 분할에서 클래스별 하위 집합을 만들어 AP50을 계산합니다. Phase 2 시작 가중치는 확보된 점수가 가장 높은 후보를 우선합니다. 최종 평가에 쓰는 전체 시험 분할에는 모델 선택에 쓰인 이미지가 포함되므로 독립 시험으로 해석할 수 없습니다.

Phase1은 YOLOv8x·640·AdamW·클래스별 15~40 epoch, Phase2는 150 epoch·lr0 =0.0005·patience =0을 구성합니다.

같은 실행의 args.yaml과 results.csv를 함께 확인합니다. 공개 CSV 9개의 지표는 학습 중 검증 분할에서 기록했습니다. 통합 모델 CSV 한 파일에는 epoch 1–11의 데이터 11행이 있습니다. 노트북의 150 epoch는 설정값입니다. 최종 평가 셀은 실행 시 v8 시험 지표를 계산합니다. v7의 mAP50 0.652는 코드에 적힌 비교값입니다. 공개 노트북에는 이 셀의 실행 출력이 저장돼 있지 않습니다.

추론 conf 0.4·IoU 0.45·640·max_det 50과 10회 준비/100회 속도 반복은 학습 설정·시험 성능과 별개입니다.

COCO 분기는 fiftyone이 필요하고 웹캠 GUI에는 headless OpenCV와 다른 표시 환경이 필요합니다.

병합·분할 셀이 merged/processed/per_class를 다시 만들기 때문에 전용 실험 경로와 이전 결과 보존을 먼저 확인합니다.

위험 문구는 탐지 객체 종류에 따른 안내이며 거리나 충돌 확률을 계산하지 않습니다.

[각 차수의 코드·조건·관측·전체 비교](docs/REVISION_INDEX.md)

<a name="️-차수와-자료-둘러보기"></a>

## 차수와 자료 둘러보기

[**전체 차수·파일별 변화 보기 →**](docs/REVISION_INDEX.md) · [English revision index](en/docs/REVISION_INDEX.md)

| 차수·자료 | 자료 폴더·원본 | 상세 설명 · 직전 비교·범위 |
| :---: | :--- | :--- |
| **기본 노트북** | [자료 폴더](docs/materials/001-step-1) · [원본 파일](safewalk_train_v8_fixed%20%281%29.ipynb) | [한글 상세](docs/materials/001-step-1/README.md) · [English](en/docs/revisions/step-1.md)<br>[전체 비교·범위](docs/revisions/step-1.patch) |
| **실험 구성과 기록** | [자료 폴더](pbl2-main) | [한글 상세](docs/revisions/step-2.md) · [English](en/docs/revisions/step-2.md)<br>[전체 비교·범위](docs/revisions/step-2.patch) |

<a name="overview"></a>

<a name="‍-제가-구현한-부분"></a>

## 제가 구현한 부분

보행 환경 8개 클래스의 데이터셋 매핑·통합, YOLO 학습·평가 노트북과 실험 기록을 정리했습니다.

<a name="-주요-개발-내용"></a>

## 주요 개발 내용

보행 안전 관련 8개 객체의 학습·평가 노트북과 실행 자료를 보관합니다.

테스트 결과로 시작 모델을 선택하는 구성입니다. 모델 선택과 독립된 성능 평가에는 별도 시험 자료가 필요합니다. 

- YOLO 학습·평가 경로를 담은 노트북입니다. 클래스 객체 검출과 실제 보행 위험 판정 성능을 구분합니다.
- 학습 데이터와 평가 설정을 노트북 셀에서 확인해야 하며, 테스트 결과를 이용한 시작 모델 선택 때문에 같은 시험 수치를 완전히 독립된 평가로 볼 수 없습니다.

**자료별 안내:** [기본](docs/versions/stage-1.md) · [전체 기록](docs/VERSIONS.md)

<a name="preview"></a>

<div id="input-processing-output"></div>

<a name="-입력처리출력"></a>

## 입력·처리·출력

| 단계 | 이 프로젝트에서 다루는 내용 |
| :---: | :--- |
| **입력** | Roboflow·COCO 등 객체 영상과 라벨 |
| **처리** | 클래스 ID 통합, YOLOv8x 클래스별 학습과 전체 미세조정 |
| **출력** | 8 클래스 탐지·평가·영상 데모 |

---

<a name="introduction"></a>

<a name="-프로젝트-소개"></a>

## 프로젝트 소개

보행환경의 여러 객체를 하나의 분류 체계로 묶어 탐지 모델을 학습하는 프로젝트입니다.

SafeWalk는 보행 환경을 구성하는 여덟 종류의 객체를 YOLO로 탐지하기 위한 학습 노트북입니다. Roboflow와 COCO 등 서로 다른 데이터의 클래스 표기를 공통 ID로 바꿔 통합하는 부분을 포함합니다.

| 기능 | 구현 내용 |
| :---: | :--- |
| **데이터 준비** | 여러 탐지 데이터셋의 다운로드·정리 |
| **클래스 통합** | 원본 라벨 이름을 공통 8 클래스 ID에 매핑 |
| **학습 단계** | 클래스별 학습과 통합 미세조정 구성 |
| **장치 설정** | GPU 확인 및 메모리에 따른 배치 크기 선택 |
| **결과 확인** | 학습 기록·그래프·모델 출력 |
| **변환 경로** | 노트북의 추론·내보내기 실험 구성 |
| **영상 데모** | `SafeWalkDetector`의 웹캠·동영상·이미지 폴더 추론 |

![흐름도 · Roboflow 등 탐지 데이터 → 클래스 이름 통합 → COCO 데이터 → 공통 8클래스 데이터 → 클래스별 학습 → 통합 미세조정 → 평가와 모델 출력](docs/images/portfolio-flow/407a49daa56991e5.png)

<details>
<summary>Mermaid 원문</summary>

```mermaid
flowchart LR
    A[Roboflow 등 탐지 데이터] --> C[클래스 이름 통합]
    B[COCO 데이터] --> C
    C --> D[공통 8클래스 데이터]
    D --> E[클래스별 학습]
    E --> F[통합 미세조정]
    F --> G[평가와 모델 출력]
```

</details>

<div id="repository-structure"></div>

<a name="-저장소-구성"></a>

## 저장소 구성

```text
.
├── safewalk_train_v8_fixed (1).ipynb
├── pbl2-main/
│   ├── safewalk_train_v8_fixed (1).ipynb
│   └── safewalk_train_v8_fixed (1)_이전도커버전.ipynb
├── docs/VERSIONS.md
└── CHANGELOG.md
```

- [최상위 학습 노트북](safewalk_train_v8_fixed%20%281%29.ipynb).
- [보존된 실험 폴더](pbl2-main/).
- [버전 기록](docs/VERSIONS.md).

<a name="-주요-기술"></a>

## 주요 기술

데이터를 준비하고 모델을 학습하는 데 Ultralytics YOLO, PyTorch, OpenCV, Roboflow, pandas, Matplotlib, PyYAML을 사용합니다.

노트북의 기본 모델은 YOLOv8x이며, GPU 메모리에 따라 배치 크기를 정하는 분기가 있습니다.

데이터셋별 `class_map`에서 비슷한 이름의 라벨을 공통 클래스로 매핑합니다. 예를 들어 보행자 표기나 계단·횡단보도의 여러 명칭을 통합하므로, 실제 다운로드한 버전의 라벨과 매핑이 일치하는지 확인해야 합니다.

<div id="quick-start"></div>

<a name="-빠른-시작"></a>

## 빠른 시작

```powershell
python -m pip install jupyterlab
python -m jupyter lab "safewalk_train_v8_fixed (1).ipynb"
```

1. 자신의 Roboflow 접근정보를 실행 환경의 `ROBOFLOW_API_KEY`에 준비합니다.
2. `PROJECT_ROOT`를 실제 실험 폴더에 맞춥니다. 원래 노트북은 `/root/pbl2-main` 경로를 사용합니다.
3. 패키지 설치·GPU 확인 셀을 읽고 실행 환경에 맞는 구성을 확인합니다.
4. 데이터셋 목록과 버전·이용 조건을 검토한 뒤 데이터 준비부터 실행합니다.
5. 학습 결과와 클래스별 지표를 확인하고 필요한 모델 출력 셀을 실행합니다.

CUDA 라이브러리 경로를 다루는 Linux 전용 셀이 있으므로 Windows 로컬 실행에서는 해당 환경 차이를 확인해야 합니다. 데이터셋과 완성 가중치는 별도로 준비합니다.

COCO 다운로드 분기는 `fiftyone.zoo`를 사용하지만 첫 설치 셀의 목록에는 `fiftyone`이 없습니다.

이 경로를 사용할 때는 별도 의존성을 준비해야 합니다.

데이터 병합·분할 셀은 기존 `merged`, `processed`, `per_class` 하위 결과를 지우고 다시 만드므로, `PROJECT_ROOT`를 전용 실험 폴더로 지정하고 이전 결과를 분리해 두세요.

<div id="data-settings"></div>

<a name="-데이터-구성과-클래스"></a>

## 데이터 구성과 클래스

| ID | 클래스 | 의미 |
| ---: | :--- | :--- |
| 0 | `bicycle` | 자전거 |
| 1 | `kickboard` | 킥보드 |
| 2 | `bollard` | 볼라드 |
| 3 | `car` | 자동차 |
| 4 | `motorcycle` | 오토바이 |
| 5 | `stairs` | 계단 |
| 6 | `crosswalk` | 횡단보도 |
| 7 | `people` | 보행자 |

<a name="️-실제-학습-설정"></a>

### 실제 학습 설정

**단계:** 병합

**코드 설정:** YOLO bbox의 5개 항목 형식을 유지하고 세그멘테이션 라인을 제외

**단계:** 테스트 확보

**코드 설정:** 볼라드·횡단보도 각각 `min(100, floor(해당 클래스 이미지 수 × 0.15))`를 우선 배정

**단계:** 나머지 분할

**코드 설정:** 강제 테스트 배정 후 남은 이미지의 74% 학습·21% 검증·나머지 테스트

**단계:** Phase 1

**코드 설정:** 클래스별 15~40 epoch, YOLOv8x, 이미지 640, AdamW

**단계:** Phase 2

**코드 설정:** 선택된 Phase 1 모델을 시작점으로 전체 클래스 150 epoch, `lr0=0.0005`, `patience=0`

**단계:** 최종 평가

**코드 설정:** `split="test"`, mAP50·mAP50-95·precision·recall

**단계:** 추론 설정

**코드 설정:** `conf=0.4`, `iou=0.45`, 이미지 640, 최대 탐지 50개

**단계:** 속도 측정

**코드 설정:** 무작위 이미지 한 장으로 준비 추론 10회 뒤 반복 추론 100회

분할 셀의 제목은 7:2:1이지만 실제 비율은 위의 강제 테스트 배정과 74:21 분할에 따라 달라집니다. 테스트 이미지를 항상 100장 확보하는 것도 아닙니다.

또한 Phase 1의 테스트 평가 값으로 Phase 2 시작 모델을 선택하므로, 같은 테스트셋의 최종 값에는 모델 선택의 영향이 포함됩니다.

데이터 이름 매핑에 일치 항목이 하나도 없을 때는 원본 ID와 대상 ID의 정렬 순서로 연결하는 fallback이 있습니다. 해당 경로가 쓰였는지 출력된 ID 매핑을 확인해야 합니다.

데이터 원본별 train·valid·test는 한데 모아 재분할하며, 이미지 내용의 중복 검출은 이 분할 코드에 없습니다.

`SafeWalkDetector`는 자전거·킥보드·자동차·오토바이 탐지에 주의 문구를 표시합니다. 거리를 계산하거나 충돌 위험을 예측하는 로직은 아닙니다. TensorRT 변환은 CUDA 환경에서 FP16 엔진을 생성하는 별도 단계이며, 속도 비교는 자신이 실행한 장치의 결과를 사용합니다.

속도 측정 셀은 무작위로 생성한 640×640 이미지 한 장에 준비 10회와 시간 측정 100회를 반복합니다. 이 측정은 사용한 장치와 추론 설정에 한정됩니다. 실제 영상의 처리와 보행 안전은 별도 검증이 필요합니다.

<a name="troubleshooting"></a>

<a name="️-문제-해결"></a>

## 문제 해결

| 증상 | 확인할 내용 |
| :--- | :--- |
| **Roboflow 인증 오류** | 본인의 환경변수와 해당 데이터셋 접근 권한 |
| **데이터 다운로드 실패** | 프로젝트·버전의 존재와 다운로드 조건 |
| **GPU 메모리 부족** | 모델 크기·배치 크기·장치 메모리 |
| **클래스 수가 다름** | 원본 라벨과 공통 `class_map` 매핑 |
| **Linux 명령 실패** | CUDA 경로 수정 셀의 운영체제 전제 |
| **COCO 분기를 건너뜀** | `fiftyone` 설치와 다운로드 오류 로그 |
| **웹캠 창을 열 수 없음** | 설치 셀은 `opencv-python-headless`를 사용하므로 GUI 표시용 OpenCV 환경 필요 |
| **영상의 한글 표시가 깨짐** | `cv2.putText`의 기본 Hershey 글꼴은 한글용 Matplotlib 설정과 별개 |
| **목표보다 성능이 낮음** | 클래스 분포·분할·실제 학습 로그를 함께 확인 |

---

<div align="center">

보행환경의 다양한 객체를 같은 기준으로 학습합니다.

</div>
