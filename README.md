# 이혁수 · Hyeoksu Lee

**경희대학교 컴퓨터공학과 · Java/Spring 기반 백엔드 개발자**

외부 API, 인증·세션, 데이터베이스와 AI 기능을 하나의 서비스로 연결합니다. **DriveMate**에서는 Spring 백엔드와 외부 API를 통합하고, 데이터의 한계에 맞춰 가격 분석 방식을 바꿨습니다. **DriveScene2Label**에서는 데이터 적재·검색 API와 GPU 모델 서빙을 연결하고, 같은 입력과 출력으로 성능 개선을 검증했습니다.

백엔드를 중심으로 데이터 처리, 모델 구조·학습, 클라우드 배포까지 경험을 넓혀 왔습니다. 기술을 많이 나열하기보다 **왜 선택했는지, 어떤 조건에서 검증했는지, 팀에서 무엇을 맡았는지**를 설명하려고 합니다.

<p>
  <img alt="Java" src="https://img.shields.io/badge/Java-9E4C16?style=flat-square">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-386C27?style=flat-square&logo=springboot&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-315A83?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-356783?style=flat-square&logo=python&logoColor=white">
  <img alt="AWS" src="https://img.shields.io/badge/AWS-293546?style=flat-square">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-176A98?style=flat-square&logo=docker&logoColor=white">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-A13D2D?style=flat-square&logo=pytorch&logoColor=white">
</p>

[DriveMate](#drivemate) · [DriveScene2Label](#drivescene2label) · [Refine AI](#refine-ai) · [TSUI](#tsui) · [연구](#연구) · [대회](#대회)

## 주요 프로젝트

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/cloud-project-mobility/make_drive_mate/blob/dde036b0c88f95a2e0241ce6d6605b30673eeb14/docs/evidence/2026-11-05/public-home-desktop.jpg"><img src="https://raw.githubusercontent.com/cloud-project-mobility/make_drive_mate/dde036b0c88f95a2e0241ce6d6605b30673eeb14/docs/evidence/2026-11-05/public-home-desktop.jpg" alt="DriveMate에서 예시 차량의 주행거리, 공매 참고 가격 분석, 정비 항목을 확인하는 홈 화면"></a>
      <br><b><a href="https://github.com/cloud-project-mobility/make_drive_mate">DriveMate</a></b><br>차량·일정·교통·공매 데이터를 연결하는 서비스<br><sub>개발 화면 · 2026-11-05</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/DriveScene2Label-Team/DriveScene2Label/blob/d26c246a7e718cc17173e0e0d6696ad9a9f41e15/docs/images/scene-workspace-2026-11-11.jpg"><img src="https://raw.githubusercontent.com/DriveScene2Label-Team/DriveScene2Label/d26c246a7e718cc17173e0e0d6696ad9a9f41e15/docs/images/scene-workspace-2026-11-11.jpg" alt="DriveScene2Label에서 여섯 방향 카메라 영상과 LiDAR 3D 라벨을 함께 검토하는 작업 화면"></a>
      <br><b><a href="https://github.com/DriveScene2Label-Team/DriveScene2Label">DriveScene2Label</a></b><br>문장으로 주행 장면을 찾아 카메라·LiDAR에서 3D 라벨을 검토하는 도구<br><sub>개발 화면 · 2026-11-11</sub>
    </td>
  </tr>
</table>

### DriveMate

**팀 프로젝트 · 서비스 기획, 구조 설계, Spring 백엔드·외부 API 통합, 데이터·AI 기능, AWS 배포**

현대 차량 정보, Google Calendar 일정, Kakao 경로·교통 정보와 공매 데이터를 결합한 차량 관리·이동 계획 서비스입니다. 초기 서비스 기획을 맡았고, 팀원이 제안한 차량 유지비·가격 분석을 추가해 서비스를 확장했습니다.

- **API 통합과 백엔드:** 팀원들의 개별 API 발급·테스트·메타데이터 조사를 바탕으로 필요한 API 환경을 추가 구성하고 통합했습니다. Spring Boot·JDBC로 계정별 차량·주행 기록, 서버 측 인증·세션, 차량 소유권과 트랜잭션을 처리하고 Python Worker와 연결했습니다. [서비스 구조](https://github.com/cloud-project-mobility/make_drive_mate/blob/051581d15c90abb580a8a61384d835efb088b8d4/README.md#L50-L73)
- **데이터에 맞춘 기술 선택:** 공매 가격 모델을 개발·재검증했습니다. ExtraTrees 모델 재학습 전후, 개발 이력에 사용된 차량·이벤트를 제외한 동일 신규 낙찰 **32건**에서 MAE가 **112.96만원 → 79.24만원**으로 줄었습니다. 다만 특정 연식·하이브리드 표본 부족과 공매가·개인 매도가의 차이가 남아, 실제 낙찰 사례를 조회하는 방식으로 전환했습니다. 이 수치는 보류 대상 입력도 포함한 소규모 공매 평가 결과입니다. [평가 조건과 전환 결정](https://github.com/cloud-project-mobility/make_drive_mate/blob/051581d15c90abb580a8a61384d835efb088b8d4/docs/decisions/auction-evidence-20261203.md#L38-L115) · [원시 결과](https://github.com/cloud-project-mobility/make_drive_mate/blob/051581d15c90abb580a8a61384d835efb088b8d4/docs/evidence/auction-evidence-20261203/results.json)
- **근거 기반 AI 상담:** 정제·중복 제거한 실제 낙찰 **31,039건**은 SQLite에서 SQL 조건으로 조회하고, 서버가 계산한 가격·유지비와 근거를 GPT가 설명하도록 구성했습니다. 제조사 문서는 차종·연식·연료로 범위를 좁힌 BM25·벡터 검색을 사용합니다. 계정·차량 등 서비스 데이터는 RDS PostgreSQL로 관리합니다. [낙찰 데이터와 SQL 검색](https://github.com/cloud-project-mobility/make_drive_mate/blob/051581d15c90abb580a8a61384d835efb088b8d4/docs/decisions/auction-evidence-20261203.md#L77-L115) · [문서 검색 방식](https://github.com/cloud-project-mobility/make_drive_mate/blob/051581d15c90abb580a8a61384d835efb088b8d4/docs/TECHNOLOGY-DECISIONS.md#L28-L42)
- **클라우드 배포:** ECS Fargate·RDS·CloudFront 배포와 EventBridge Scheduler·Lambda 알림 작업, GitHub Actions 기반 배포 환경을 구성했습니다. [서비스 통합·서울 ECS 배포](https://github.com/cloud-project-mobility/make_drive_mate/pull/15)

**개발과 협업:** 기획·구조 설계·기술 선택을 맡고, AI 코딩 도구를 활용해 구현했습니다. 팀원들은 API 조사와 기능 제안뿐 아니라 Google OAuth·Calendar 연동, 세션 복원, DB 조회와 배포 안정화에도 기여했습니다. [Calendar 연동](https://github.com/cloud-project-mobility/make_drive_mate/pull/3) · [DB 조회 개선](https://github.com/cloud-project-mobility/make_drive_mate/pull/18) · [배포 안정화](https://github.com/cloud-project-mobility/make_drive_mate/pull/32)

<details>
  <summary><b>이전 구현에서 이어온 검증 기록</b></summary>

온비드 원본 바이트와 SHA-256을 보존하고, 파일 가져오기 성공과 최초 수집의 완전성 검증을 구분했습니다. AI 상담의 이전 구현에서는 근거 목록에 없는 ID나 임의의 가격을 인용하면 답변을 보류하도록 검사했습니다.

[원본 보존 테스트](https://github.com/cloud-project-mobility/make_drive_mate/blob/daa2a2436bbceabb99c752da960313e4d429667f/backend/scripts/test_onbid_import.py#L38-L52) · [이전 응답 검증 코드](https://github.com/cloud-project-mobility/make_drive_mate/blob/d55c27dfa5066bc31454619593d791e27db59187/backend/scripts/assistant_worker.py#L139-L175) · [초기 서비스 구조](https://github.com/cloud-project-mobility/make_drive_mate/blob/dde036b0c88f95a2e0241ce6d6605b30673eeb14/README.md#L65-L90)

</details>

### DriveScene2Label

**팀 프로젝트 · 데이터 적재·검색 백엔드, AI 모델 서빙 및 성능 최적화**

nuScenes 원본을 올리면 원하는 주행 장면을 자연어로 찾고, 선택한 장면의 3D 라벨을 생성·수정할 수 있습니다. 저는 Spring JDBC로 메타데이터를 PostgreSQL에 적재하는 경로를 구성하고, Spring API를 CLIP 검색 및 VESPA 라벨링 작업과 연결했습니다. 원본은 S3, 메타데이터·라벨은 PostgreSQL에 저장합니다. 2026-12-03 검증 환경은 서울 ECS Fargate의 웹·Spring API와 EC2 L4의 모델 서버로 구성했습니다. [데이터 적재 코드](https://github.com/DriveScene2Label-Team/DriveScene2Label/commit/98700f1015055a306bd38ebda93e1ff7d1947be5) · [서비스 통합 기록](https://github.com/DriveScene2Label-Team/DriveScene2Label/commit/88847a981ecdb43c9daaa3b129be575558c5da79)

| 느려진 구간 | 바꾼 점 | 같은 입력으로 비교한 결과 |
| --- | --- | --- |
| 이미지 검색 인덱싱 구간 | 일괄 조회에서 이미 받은 원본 정보를 재사용해 이미지마다 반복되던 DB 조회를 줄였습니다. | **49.2초 → 42.9초**. 이미지 474장, 전후 3쌍의 중앙값. 벡터 1,422쌍과 검색 결과 54개가 일치했습니다. |
| 문장으로 전체 데이터 검색 | PostgreSQL에서 거리 계산 결과를 재사용하고, 검색 트랜잭션에 맞는 실행 계획을 선택했습니다. 같은 문장의 CLIP 임베딩은 프로세스 내 LRU 캐시로 재사용했습니다. | **5.43초 → 0.246초**. 모델을 예열한 뒤 같은 문장을 반복한 로컬 HTTP 시험의 전체 데이터 검색 중앙값. 두 검색 범위를 포함한 전후 응답 54쌍이 일치했습니다. |
| Grounding DINO 이미지 특징 계산 | 같은 이미지의 Backbone 특징과 위치 임베딩을 클래스 간 재사용했습니다. 텍스트와 결합하는 후속 연산은 유지했습니다. | **26.88초 → 19.76초**. RTX 5060 Ti, 동일 키프레임의 카메라 6장·10종 검출, 교차 3회 중앙값. Backbone 실연산 **60회 → 6회**, 검출 45개의 클래스·점수·좌표·순서가 일치했습니다. 전체 모델 forward는 60회로 동일합니다. |
| TensorRT 비교 실험 | 서울 L4에서 PyTorch Backbone 재사용 경로와 TensorRT 혼합 FP16·배치 6을 비교했습니다. | **33.60초 → 27.95초**. 동일 단일 키프레임의 전체 처리 시간. 검출 45개·최종 3D 박스 24개, 중심 좌표 차이 0m, 2D 모서리 최대 차이 1px였습니다. |

[인덱싱 실험 기록](https://github.com/DriveScene2Label-Team/DriveScene2Label/blob/d26c246a7e718cc17173e0e0d6696ad9a9f41e15/docs/optimization-results-2026-11-18.md#L66-L79) · [검색 SQL과 캐시 변경](https://github.com/DriveScene2Label-Team/DriveScene2Label/commit/725c7e3903f87d9c161da81fed92ad1061d29b53) · [검색 API 측정 조건](https://github.com/DriveScene2Label-Team/DriveScene2Label/blob/d26c246a7e718cc17173e0e0d6696ad9a9f41e15/docs/optimization-resume-2026-11-18.md#L84-L93) · [이미지 특징 재사용 실험](https://github.com/DriveScene2Label-Team/DriveScene2Label/blob/d6dbecedda29b6eb9b8e24a23f4409ea5fcde343/docs/evidence/vespa-one-frame-2026-11-30/README.md#L5-L22) · [TensorRT 비교 기록](https://github.com/DriveScene2Label-Team/DriveScene2Label/blob/d6dbecedda29b6eb9b8e24a23f4409ea5fcde343/docs/performance/dataset-uploads-20261203/README.md#L123-L132)

12월 3일 운영 실행에서 확인한 모델은 **PyTorch + Backbone 재사용**입니다. TensorRT 수치는 별도 격리 실험이며, 서비스 전체에 적용한 성능이나 반복 측정 중앙값으로 해석하지 않습니다. [배포 환경](https://github.com/DriveScene2Label-Team/DriveScene2Label/blob/d6dbecedda29b6eb9b8e24a23f4409ea5fcde343/README.md#L58-L65) · [운영 실행 기록](https://github.com/DriveScene2Label-Team/DriveScene2Label/blob/d6dbecedda29b6eb9b8e24a23f4409ea5fcde343/docs/performance/dataset-uploads-20261203/README.md#L80-L82)

## 프로젝트와 교육

### Refine AI

**2025.12 · 디자인적사고 팀 과제 · 프롬프트 엔지니어링·DB 조회 쿼리 담당**

`FastAPI` · `OpenAI API` · `SQLite` · `SQLAlchemy` · `Jinja2`

짧은 요청을 용도에 맞는 프롬프트로 다듬는 웹 서비스입니다. 예를 들어 <strong>“사이버펑크 스타일의 미래 도시 야경”</strong>을 이미지 분야로 요청하면, GPT-4o가 카메라 구도와 조명 조건을 담은 영문 지시문을 제안합니다.

저는 프롬프트 엔지니어링과 DB 조회 쿼리를 맡았습니다. 개선문·분류·맥락 및 출력 형식의 누락 여부·작성 팁을 구조화하는 프롬프트를 다뤘고, 저장된 요청을 조회하는 백엔드 작업을 경험했습니다. 프롬프트 설계에서 API·데이터 조회로 관심을 넓힌 경험입니다. [프로젝트와 실행 방법](https://github.com/leehyeoksu/refine-prompt) · [프롬프트 설계와 모델 호출](https://github.com/leehyeoksu/refine-prompt/blob/e9d2c14b821fc1019aa08b0c63d87de9024c004c/app/services/service.py#L63-L113) · [저장·조회·통계 API](https://github.com/leehyeoksu/refine-prompt/blob/e9d2c14b821fc1019aa08b0c63d87de9024c004c/app/routers/prompt.py#L15-L55)

### TSUI

**WASSUP EST AI 모델 개발자 양성과정 13기** · 이스트소프트 · 2025.11.18–2026.04.10 수료  
**팀 프로젝트 · 모델 아키텍처 설계·학습 담당**

트럼프 발언과 업종별 ETF 데이터를 결합해 다음 시점의 시장 불확실성 지수(TSUI)를 예측했습니다. 팀원들은 데이터 수집·전처리와 도메인 정보를 지원했고, 저는 모델 아키텍처 설계와 학습을 맡았습니다.

- **모델 구조:** RoBERTa의 발언 표현으로 13개 ETF와 NONE의 가중치를 계산하고, 가중 OHLC 시장 데이터·과거 TSUI 5개 시점·텍스트 존재 여부를 결합하는 회귀 모델을 설계했습니다.
- **학습:** 사전학습 RoBERTa를 포함한 전체 모델을 미세조정하고 학습·검증·추론 경로를 구현했습니다.

[모델 개발 기록](https://github.com/leehyeoksu/-teamproject/commit/6950680c77beeb5a852075ed823dda93c3ace71b) · [모델 아키텍처](https://github.com/leehyeoksu/-teamproject/blob/6950680c77beeb5a852075ed823dda93c3ace71b/model/tsui/model.py) · [학습 코드](https://github.com/leehyeoksu/-teamproject/blob/6950680c77beeb5a852075ed823dda93c3ace71b/model/tsui/train.py)

## 연구

### DeiT의 Attention Sink 완화를 위한 게이트 기반 Self-Attention 구조

**2026 한국컴퓨터종합학술대회(KCC) 포스터 · 공동저자**

배구 선수가 나온 사진에서 모델이 배경의 몇몇 패치에 높은 어텐션을 주는 이유가 궁금했습니다. 특정 토큰에 어텐션이 몰리는 *attention sink* 연구와 언어모델의 게이트 실험을 읽고, <strong>“불필요한 어텐션 출력을 줄일 수 있다면, DeiT에서도 배경 패치에 몰리는 경향이 달라질까?”</strong>라는 가설을 세웠습니다.

- **설계와 구현.** 여러 어텐션 헤드의 출력을 합친 뒤 출력 투영층을 통과하기 직전에, 입력에 따라 0~1 값을 내는 시그모이드 게이트를 적용했습니다. 전체 12개 층에서 패치 토큰의 출력을 조절하고, 이미지 전체의 정보를 모아 분류하는 CLS 토큰의 게이트는 1로 유지했습니다. [게이트 구현](https://github.com/leehyeoksu/gated-vit-attention-study/blob/1b48e881891e5365b8e3fd3081af56312579c4de/src/re_make_Gate.py#L87-L105)
- **결과와 해석.** Tiny ImageNet의 한 번의 학습 기록에서 최고 검증 정확도는 기본 모델 **82.10%**, 게이트 모델 <strong>80.71%</strong>였습니다. 정확도는 1.39%p 낮아졌습니다. 논문의 선수 사진에서는 일부 헤드의 강한 어텐션이 사람 쪽에 모이는 변화를 관찰했습니다. Transformer 내부 구조를 수정하고 분류 성능과 어텐션 분포를 함께 비교했습니다. 여러 seed 평균이나 독립 테스트 결과는 아니며, 관찰한 변화의 일반화는 후속 실험 과제로 남겼습니다. [실험 결과와 시각화](https://github.com/leehyeoksu/gated-vit-attention-study/blob/1b48e881891e5365b8e3fd3081af56312579c4de/README.md#L82-L114)

<details>
  <summary><b>실험 그림 보기 · 마지막 층에서 여섯 헤드가 본 이미지 영역</b></summary>
  <p>각 열은 하나의 어텐션 헤드입니다. 첫째 줄은 기본 모델, 둘째 줄은 게이트 모델에서 CLS가 이미지 패치에 준 어텐션입니다. 셋째 줄은 두 값의 차이, 마지막 줄은 게이트 값입니다.</p>
  <img width="680" alt="DeiT 마지막 층의 여섯 헤드에 대해 기본 모델과 게이트 모델의 어텐션 분포, 두 모델의 차이, 게이트 값을 비교한 그림" src="https://raw.githubusercontent.com/leehyeoksu/gated-vit-attention-study/1b48e881891e5365b8e3fd3081af56312579c4de/docs/images/deit_layer_11_comparison.png">
</details>

## 대회

### 이어줄게 · KHUTHON 2026 우수상

첨성대를 3D로 둘러본 사람이 문화유산을 소재로 창작하고 실제 방문까지 이어갈 수 있는 서비스입니다. 저는 팀원들과 해커톤 시간 안에 어떤 창작 기능을 실시간으로 제공할지 논의하고 기술 선택과 시연 버전 테스트에 참여했습니다. 이미지에는 OpenAI 생성 API를 연결하고, 음악과 영상에는 분위기별로 준비한 콘텐츠를 썼습니다. 예를 들어 ‘사이버 신라’를 고르면 사용자가 쓴 문장에 네온 조명과 신라 문양, 첨성대 형태를 유지하는 조건을 함께 담아 포스터를 생성합니다. [기획서](https://github.com/leehyeoksu/khuthon_chuchuss/blob/0d1783aa7135fcc004acfa4ae1941a18a1327c6f/01_기획.md#L151-L167) · [스타일별 프롬프트](https://github.com/leehyeoksu/khuthon_chuchuss/blob/0d1783aa7135fcc004acfa4ae1941a18a1327c6f/ieojulge/src/data/contentMap.ts#L27-L51)

### 이어집 · 2026 Let’s GO! COSS 스타트업 경진대회 최우수상

원룸 사진만으로 방의 깊이나 가구 사이 간격을 판단하기 어려운 점에서 출발했습니다. 팀원들과 중개업소의 상담 흐름, 도입 비용과 수익모델을 검토하고, 저는 **VR/웹 프로토타입과 시연 흐름의 기술 구현**을 맡았습니다. 기획 총괄·문제 정의와 시장조사·수익구조·경쟁분석은 팀원들이 담당했습니다.

휴대폰으로 방을 3D 스캔했을 때 흰 점 형태의 노이즈를 확인했고, 품질 개선을 검토하며 Tripo AI를 활용했습니다. 시제품에서는 촬영 경로를 따라 방이 잘 보이는 위치를 차례로 둘러보도록 구성했습니다. [프로젝트](https://github.com/leehyeoksu/ieojip-vr-demo) · [문제 정의·사업성·팀 역할](https://github.com/leehyeoksu/ieojip-vr-demo/blob/bef39844b6c3458c14f009a784175715f2dcb8c9/1_기획소개.md) · [시연 경로를 정한 이유](https://github.com/leehyeoksu/ieojip-vr-demo/blob/1e9d35d2a7e80f6d25aeeff405a80f4d92162ed0/7_프론트_시연_운영가이드.md#L5-L11)
