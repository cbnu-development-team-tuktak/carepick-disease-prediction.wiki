# 🩺 케어픽 질병예측 모델 위키  

## 📌 프로젝트 소개

본 프로젝트는 **자연어 입력으로 진료과 및 질병을 예측하는 자가진단 시스템**을 개발하는 것을 목표로 합니다.  

사용자는 증상이나 상황을 서술한 문장을 입력하고, 시스템은 이를 분석하여 관련된 **질병을 예측**하고, 해당 질병을 진료하는 **의료 기관(병원, 의사)을 추천**합니다. 

이 과정은 사용자 중심의 의료 정보 접근성을 높이고, 적절한 진료과 선택에 도움을 주기 위한 것입니다.  

---

## 🧪 연구 방향
현재 다음과 같은 **두 가지 접근 방식**으로 예측 모델을 연구 중입니다:

- **김윤태 팀원의 접근**  
  사용자의 입력 문장에서 먼저 **진료과(Specialty)**를 예측한 뒤,<br>해당 진료과에 속한 **질병(Disease)**들 중 하나를 추론하는 **2단계 접근 방식**을 연구 중입니다.  

- **김창현 팀원의 접근**  
  입력 문장을 기반으로 **바로 질병을 예측**하여,<br>
  별도의 진료과 예측 과정을 생략하는 **단일 질병 예측 방식**을 개발하고 있습니다.  

각 방식은 예측 정확도, 모델의 해석 가능성, 추후 병원 추천과의 연계 측면에서 비교 분석되며, 실제 서비스에 적합한 모델 구조를 선별할 예정입니다.  

이 예측 시스템은 **자가진단 → 진료과 추천 → 병원 필터링**의 전체 흐름으로 확장되어, 케어픽의 핵심 기능으로 자리 잡을 예정입니다.

---
## 📑 문서 가이드  
- [🦠 훈련 대상 질병 목록](https://github.com/cbnu-development-team-tuktak/carepick-disease-prediction/wiki/%ED%9B%88%EB%A0%A8-%EB%8C%80%EC%83%81-%EC%A7%88%EB%B3%91-%EB%AA%A9%EB%A1%9D)
- [🧷 훈련 데이터 생성](https://github.com/cbnu-development-team-tuktak/carepick-disease-prediction/wiki/훈련-데이터-생성)
- [🧠 학습 과정](https://github.com/cbnu-development-team-tuktak/carepick-disease-prediction/wiki/학습-과정)
- [🧪 테스트 데이터 생성](https://github.com/cbnu-development-team-tuktak/carepick-disease-prediction/wiki/테스트-데이터-생성)
- [📝 평가 지표](https://github.com/cbnu-development-team-tuktak/carepick-disease-prediction/wiki/%ED%8F%89%EA%B0%80-%EC%A7%80%ED%91%9C)
- [🔮 예측 과정](https://github.com/cbnu-development-team-tuktak/carepick-disease-prediction/wiki/예측-과정)
- [📊 예측 결과](https://github.com/cbnu-development-team-tuktak/carepick-disease-prediction/wiki/%EC%98%88%EC%B8%A1-%EA%B2%B0%EA%B3%BC)
- [🔍 예측 결과 분석](https://github.com/cbnu-development-team-tuktak/carepick-disease-prediction/wiki/%EC%98%88%EC%B8%A1-%EA%B2%B0%EA%B3%BC-%EB%B6%84%EC%84%9D)

