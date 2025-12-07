# AI Timeline Data Schema

This document defines the data structure used for `timeline_data.js`. Use this schema when converting raw data (e.g., from chat logs, news feeds) into the application format.

## Data Format

The data is stored as a JavaScript Array of Objects.
File Location: `src/data/timeline_data.js`

```javascript
const AI_TIMELINE_DATA = [
    { /* Event Object 1 */ },
    { /* Event Object 2 */ }
];
```

## Event Object Structure

Each event object represents a single node on the timeline.

| Field | Type | Required | Description | Example |
| :--- | :--- | :--- | :--- | :--- |
| `id` | String | **Yes** | Unique identifier. Suggested format: `evt_###` | `"evt_001"` |
| `date` | String | **Yes** | ISO 8601 Date string (YYYY-MM-DD). Used for sorting. | `"2025-01-15"` |
| `type` | String | **Yes** | Determines the tag color. <br>Values: `model`, `news`, `hardware`, `benchmark`, `image`, `video`, `tool` | `"model"` |
| `category` | String | No | Sub-classification for filtering (future Use). | `"foundation"`, `"open-source"` |
| `title` | String | **Yes** | Main headline of the event. | `"GPT-5 Launch"` |
| `description` | String | **Yes** | Brief summary (1-2 sentences). | `"OpenAI releases..."` |
| `connections` | Array | No | IDs of related events to draw lines to. | `["evt_002", "evt_005"]` |
| `metrics` | Object | No | Key-value dictionary of benchmark scores. | `{"MMLU": "90%"}` |
| `links` | Array | No | List of external resources. | `[{ "text": "Blog", "url": "..." }]` |

## Detailed Field breakdown

### 1. `type`
Controls the color coding of the tag.
- `model`: (Blue/Indigo) Foundation models, LLMs.
- `news`: (Purple) Regulations, company announcements, drama.
- `hardware`: (Pink) Chips, GPUs, Clusters.
- `benchmark`: (Green) Evaluation sets, reports.
- `image`: (Orange) Image generation models.
- `video`: (Rose) Video generation models.
- `tool`: (Cyan) Coding agents, IDEs, CLI tools.

### 2. `connections`
This is the core "interactive" feature. 
- Use this to link a **Model** to its **Hardware** (e.g., Grok 3 -> Nvidia B300).
- Link a **Fine-tune** to its **Foundation** (e.g., Llama 4 Uncensored -> Llama 4).
- Link a **Benchmark** to the **Models** it evaluates.

### 3. `metrics`
Optional JSON object for highlighting numbers in the modal view.
```json
"metrics": {
    "MMLU": "88.5%",
    "GSM8K": "92.0%",
    "Context Window": "1M"
}
```

## Example JSON Representation

```json
{
    "id": "evt_025",
    "date": "2025-06-15",
    "type": "model",
    "category": "open-source",
    "title": "Llama 4-400B",
    "description": "Meta releases the largest open weights model to date. Training compute estimated at 5e25 FLOPs.",
    "connections": ["evt_002"],
    "metrics": {
        "MMLU": "89.2%",
        "HumanEval": "85%"
    },
    "links": [
        { "text": "HuggingFace", "url": "https://huggingface.co/..." }
    ]
}
```

## 📋 AI 프롬프트 템플릿 (복사 & 붙여넣기용)

채팅 로그나 뉴스 데이터를 분석할 때 아래 내용을 LLM에게 붙여넣으세요:

> "제공된 텍스트/채팅 로그를 분석해서 2025년의 주요 AI 사건들을 추출해줘.
> 결과는 반드시 아래 스키마 규칙을 따르는 **JSON 객체 배열(Array of Objects)** 포맷이어야 해.
>
> **스키마 규칙:**
> - `id`: 유니크한 문자열 ID (예: 'evt_001').
> - `date`: 'YYYY-MM-DD' 형식.
> - `type`: 다음 중 하나 선택 ['model', 'image', 'video', 'hardware', 'news', 'benchmark', 'tool'].
> - `category`: 짧은 소분류 영문 문자열 (예: 'foundation', 'chip', 'coding').
> - `title`: 간결한 제목 (한국어 가능).
> - `description`: 1~2문장의 사건 요약 (한국어 가능).
> - `metrics`: (선택사항) 벤치마크 점수 객체 (예: {'MMLU': '90%'}).
> - `connections`: (선택사항) 연관된 사건들의 ID 배열.
>
> 오직 JSON 배열만 출력해줘."

