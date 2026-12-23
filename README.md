# FastAPI Multilingual Sentiment Analysis

Hugging Face 사전학습 다국어 감정분석 모델(`tabularisai/multilingual-sentiment-analysis`)을 **FastAPI + Jinja2**로 서빙하는 웹 애플리케이션입니다.

[![CI](https://github.com/sonsw4010-cmyk/fastapi_sentiment/actions/workflows/ci.yml/badge.svg)](https://github.com/sonsw4010-cmyk/fastapi_sentiment/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-Transformers-FFD21E?logo=huggingface&logoColor=black)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)

---

## 1. 프로젝트 개요

- 사용자가 웹 화면에 한국어·영어 등 다국어 문장을 입력하면 실시간으로 감정 라벨과 신뢰도(`score`)를 분석해 반환합니다.
- 모델 중복 로딩으로 인한 응답 지연을 막기 위해 `@lru_cache(maxsize=1)` 기반 **싱글톤 모델 캐싱**을 적용했습니다.

---

## 2. 주요 기능 및 아키텍처

```text
Browser (Jinja2 UI)
  ├── GET  /predict/  → 감정분석 입력 화면 렌더링
  ├── POST /predict/  → 텍스트 전처리 → Hugging Face Pipeline 추론 → 결과(label, score) 렌더링
  └── GET  /health    → 서버 헬스체크 ({"status": "ok"})
```

- **다국어 감정 분류:** `tabularisai/multilingual-sentiment-analysis` (`max_length=512`, `truncation=True`)
- **모델 캐싱:** 최초 요청 시 1회 로딩 후 프로세스 메모리에 유지하여 추론 지연 최소화
- **웹 UI & 테스트:** Jinja2 템플릿 + 커스텀 CSS 및 `pytest` 기반 웹 라우트 검증(`tests/test_web.py`)

---

## 3. 프로젝트 구조

```text
fastapi_sentiment/
├── main.py                  # FastAPI 앱 진입점, 정적 파일 마운트, /health 엔드포인트
├── model_test.py            # 모델 단독 추론 테스트 스크립트
├── requirements.txt         # 의존성 패키지 목록
├── sentiment/
│   ├── hf_model.py          # Hugging Face pipeline 로딩 및 @lru_cache 캐싱
│   └── router.py            # GET/POST /predict/ 라우터 및 결과 정규화
├── templates/
│   ├── base.html            # 공통 레이아웃
│   └── sentiment/
│       └── predict.html     # 감정분석 입력·결과 화면
├── static/css/sentiment.css # 화면 스타일시트
└── tests/test_web.py        # pytest 자동화 테스트
```

---

## 4. 실행 방법

```bash
# 1. 가상환경 생성 및 활성화
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 2. 의존성 설치
pip install -r requirements.txt

# 3. 서버 실행
uvicorn main:app --reload --port 8000
```

- 감정분석 웹 화면: `http://127.0.0.1:8000/predict/`
- Swagger API 문서: `http://127.0.0.1:8000/docs`
- 테스트 실행: `pytest` (또는 `pytest tests/`)

---

## 5. 배운 점 & 핵심 포인트

- **AI 모델 서빙 최적화:** 요청마다 모델을 다시 불러오지 않도록 `functools.lru_cache`로 1회 로딩 구조를 구성했습니다.
- **관심사 분리:** 앱 진입점(`main.py`), 라우팅(`router.py`), 모델 로딩(`hf_model.py`)을 분리해 유지보수성과 테스트 용이성을 높였습니다.
