# 인공지능 시인 (AI Poetry Generator)

## 프로젝트 개요
LangChain과 OpenAI GPT-4o-mini 모델을 활용한 한국어 시 생성 웹 애플리케이션입니다. 사용자가 입력한 주제를 바탕으로 아름다운 한국어 시를 자동으로 생성합니다.

## 주요 기능
- **시 주제 입력**: 사용자가 원하는 주제를 입력
- **AI 기반 시 생성**: OpenAI GPT-4o-mini 모델을 사용한 고품질 시 작성
- **API 키 관리**: 사이드바를 통한 안전한 API 키 입력
- **실시간 피드백**: 로딩 상태 표시 및 오류 처리

## 기술 스택
- **Frontend**: Streamlit
- **AI Framework**: LangChain
- **Language Model**: OpenAI GPT-4o-mini
- **Python Version**: 3.x

## 설치 방법

### 1. 저장소 클론
```bash
git clone <repository-url>
cd <project-directory>
```

### 2. 가상환경 생성 (권장)
```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

### 3. 필요한 패키지 설치
```bash
pip install -r requirements.txt
```

## 사용 방법

### 1. 애플리케이션 실행
```bash
streamlit run app.py
```

### 2. 웹 브라우저 접속
- 자동으로 브라우저가 열리며, 일반적으로 `http://localhost:8501`에서 접속 가능합니다.

### 3. API 키 설정
- 좌측 사이드바에서 OpenAI API 키를 입력합니다.
- API 키는 `sk-`로 시작하는 형식입니다.
- [OpenAI 플랫폼](https://platform.openai.com/api-keys)에서 발급받을 수 있습니다.

### 4. 시 생성
1. 메인 화면에서 시의 주제를 입력합니다.
2. "시 작성 요청하기" 버튼을 클릭합니다.
3. AI가 생성한 시를 확인합니다.

## 주요 의존성 패키지

| 패키지 | 버전 | 용도 |
|--------|------|------|
| langchain | 1.0.5 | AI 체인 구성 프레임워크 |
| langchain-core | 1.0.4 | LangChain 핵심 기능 |
| langchain-openai | 1.0.2 | OpenAI 모델 통합 |
| openai | 2.7.2 | OpenAI API 클라이언트 |
| streamlit | - | 웹 UI 프레임워크 |
| pydantic | 2.12.4 | 데이터 검증 |

## 프로젝트 구조
```
.
├── app.py              # 메인 애플리케이션 파일
├── requirements.txt    # 프로젝트 의존성 목록
└── README.md          # 프로젝트 문서 (이 파일)
```

## 코드 구조 설명

### app.py
```python
# 주요 컴포넌트:
# 1. API 키 입력 (사이드바)
# 2. 시 주제 입력 (메인 화면)
# 3. LangChain 체인 구성
#    - ChatPromptTemplate: 프롬프트 템플릿
#    - init_chat_model: GPT-4o-mini 모델 초기화
#    - StrOutputParser: 결과 파싱
# 4. 오류 처리 및 사용자 피드백
```

## 오류 처리
- **API 키 미입력**: 사용자에게 API 키 입력 요청
- **주제 미입력**: 시의 주제 입력 요청
- **API 오류**: API 키 유효성 또는 권한 문제 안내
- **일반 오류**: 구체적인 오류 메시지 표시

## 보안 고려사항
- API 키는 `type="password"`로 마스킹되어 입력됩니다.
- API 키는 환경 변수로 설정되어 세션 내에서만 유지됩니다.
- 소스 코드에 API 키를 하드코딩하지 않습니다.

## 개선 가능 사항
- [ ] API 키를 환경 변수 파일(.env)로 관리
- [ ] 생성된 시 저장 기능
- [ ] 다양한 시 스타일 선택 옵션
- [ ] 시 생성 히스토리 기록
- [ ] 다국어 시 생성 지원
- [ ] 시의 길이 조절 옵션

## 라이선스
프로젝트 라이선스를 여기에 명시하세요.

## 문의
프로젝트 관련 문의사항이 있으시면 이슈를 등록해주세요.

---

**Note**: OpenAI API 사용 시 비용이 발생할 수 있습니다. [OpenAI 가격 정책](https://openai.com/pricing)을 확인하세요.