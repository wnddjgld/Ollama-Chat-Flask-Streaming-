# Ollama Chat Flask Streaming

Flask 기반으로 로컬 LLM(Ollama)과 실시간 스트리밍 대화를 제공하는 웹 애플리케이션 프로젝트입니다.

---

## 📌 주요 특징

- **Ollama API 연동**: 로컬에서 구동되는 Ollama 엔진과 실시간 통신
- **실시간 스트리밍 응답 (Streaming Response)**: 대기 시간 없이 토큰 단위로 답변을 실시간 출력
- **경량화된 웹 인터페이스**: Flask 템플릿 기반 UI (`templates/index2.html`, `index3.html`)
- **손쉬운 확장성**: 원하는 모델(`llama3`, `mistral`, `gemma` 등)을 손쉽게 설정 및 교체 가능

---

## 📂 프로젝트 구조

```text
Ollama-Chat-Flask-Streaming/
├── main.py                  # Flask 애플리케이션 메인 엔드포인트 및 스트리밍 로직
├── templates/
│   ├── index2.html          # 채팅 UI 템플릿 (버전 1)
│   └── index3.html          # 채팅 UI 템플릿 (버전 2 / 개선 버전)
└── README.md                # 프로젝트 안내 문서
```

---

## ⚙️ 사전 요구 사항 (Prerequisites)

1. **Python 3.8 이상** 설치
2. **Ollama** 설치 및 실행
   - 공식 홈페이지: https://ollama.ai/
   - 터미널에서 원하는 모델 사전 다운로드:
     ```bash
     ollama pull llama3
     # 또는
     ollama pull mistral
     ```

---

## 🚀 설치 및 실행 방법

### 1. 저장소 클론 및 이동
```bash
git clone <저장소-URL>
cd Ollama-Chat-Flask-Streaming
```

### 2. 가상환경 생성 및 활성화 (권장)
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. 필수 패키지 설치
```bash
pip install flask requests
```

### 4. Ollama 서비스 실행 확인
백그라운드 또는 별도 터미널에서 Ollama가 동작 중이어야 합니다.
```bash
ollama serve
```

### 5. Flask 애플리케이션 실행
```bash
python main.py
```

브라우저를 열고 `http://127.0.0.1:5000` (또는 콘솔에 표시된 주소)로 접속합니다.

---

## 💡 주요 동작 원리

1. 사용자가 웹 브라우저에서 메시지를 입력하고 전송합니다.
2. Flask 서버(`main.py`)가 해당 요청을 수신하여 로컬 Ollama API(`http://localhost:11434/api/generate` 또는 `/api/chat`)로 스트리밍 요청을 보냅니다.
3. Ollama로부터 수신되는 청크(chunk) 단위 토큰 데이터를 클라이언트로 스트리밍(SSE / Chunked Transfer) 전송합니다.
4. 프론트엔드(`index2.html` / `index3.html`)에서 `ReadableStream`을 통해 실시간으로 텍스트를 화면에 렌더링합니다.

---

## 📝 커스터마이징 팁

- **모델 변경**: `main.py` 내 `model` 파라미터 값을 로컬에 설치된 모델명(예: `llama3:8b`, `qwen2.5`, `mistral`)으로 변경하여 사용할 수 있습니다.
- **UI 교체**: `main.py`의 렌더 템플릿 경로를 `index2.html` 또는 `index3.html`로 전환하여 선호하는 UI 버전을 적용할 수 있습니다.
