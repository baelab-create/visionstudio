# VisionStudio Standalone

멀티 AI 모델 패션 화보 & 극사실 스튜디오. 서버 없이 HTML 파일 하나로 실행됩니다.

## 지원 AI 공급자
- Google Gemini (직접 연결)
- OpenRouter (통합 멀티 AI)
- OpenAI Image API
- **xAI Grok (Grok Imagine)**: `api.x.ai/v1/images/edits`, `/v1/images/generations`
- 사용자 지정 OpenAI 호환 API

## 사용법
1. `index.html`을 브라우저로 엽니다 (또는 GitHub Pages 주소).
2. 상단 **[AI 모델 · API 연결 설정]**에서 API 키를 입력합니다. 키는 각자의 브라우저 `localStorage`에만 저장됩니다.
3. 1번 Main Model Face를 등록하고 생성합니다.
4. 1·2·3번 슬롯(얼굴·포즈·의상)은 최근 사용한 이미지 3개씩이 브라우저(IndexedDB)에 저장되며, 슬롯 아래 썸네일을 눌러 다시 불러올 수 있습니다.

> 주의: API 키는 브라우저에 평문으로 저장되므로 공용 PC에서는 사용 후 삭제하세요.
