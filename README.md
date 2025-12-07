# AI Timeline 2025 🤖

2025년 인공지능 산업의 주요 이벤트를 시각화한 인터랙티브 타임라인 웹앱입니다.

## 📸 Features

- **타입 필터**: Model / Image / Video / Tool / News / Hardware 별 필터링
- **시간 그룹핑**: 월별 / 분기별 빠른 탐색
- **Quick Navigation**: 원하는 시점으로 즉시 이동
- **반응형 디자인**: 모바일 퍼스트 UI
- **Data Editor**: 이벤트 데이터 편집 도구 (`/editor.html`)

## 🚀 Quick Start

```bash
# 로컬 서버 실행 (Python)
python -m http.server 8080

# 브라우저에서 접속
http://localhost:8080
```

## 📁 Project Structure

```
ai-timeline-2025/
├── index.html          # 메인 타임라인 페이지
├── editor.html         # 데이터 편집기
├── src/
│   ├── styles/
│   │   └── main.css    # 스타일시트
│   ├── scripts/
│   │   └── app.js      # 앱 로직
│   └── data/
│       └── timeline_data.js  # 이벤트 데이터
└── README.md
```

## 📊 Data Schema

각 이벤트는 다음 구조를 따릅니다:

```javascript
{
  id: "evt_001",
  date: "2025-01-20",
  type: "model",          // model, image, video, tool, news, hardware
  category: "llm",
  title: "이벤트 제목",
  title_en: "Event Title",
  description: "상세 설명",
  links: [{ text: "Link", url: "https://..." }],
  metrics: { "벤치마크": "점수" }
}
```

## 🛠 Technologies

- **Pure Vanilla**: HTML + CSS + JavaScript (No frameworks)
- **Fonts**: Space Grotesk, Outfit (Google Fonts)
- **Design**: Premium Dark Theme with type-based color coding

## 📝 Data Editor

`/editor.html`에서 데이터 편집 가능:
- 이벤트 추가/수정/삭제
- 검색 및 필터
- JSON Export

## 👤 Author

**Tiny Flowlab (작은흐름 연구소)**  
Created by Tiny

---

© 2025 Tiny Flowlab. All rights reserved.
