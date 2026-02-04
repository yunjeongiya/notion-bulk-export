# notion-bulk-export

Notion 데이터베이스 대량 추출 도구. 페이지 본문까지 포함해서 JSON/CSV로 내보냅니다.

asyncio 병렬 처리로 수천 개 페이지도 빠르게 추출합니다.

## 왜 필요한가?

Notion 공식 Export는 대량 데이터에서 자주 실패하고, API는 rate limit이 빡빡합니다. 이 도구는 두 문제를 모두 해결합니다:

- **병렬 요청** (동시 요청 수 설정 가능)으로 빠른 속도
- **Exponential backoff**로 rate limit 자동 대응
- **체크포인트 & 이어하기**로 대량 작업에서도 진행 상황을 잃지 않음

## 빠른 시작

```bash
pip install notion-bulk-export
```

```bash
notion-bulk-export --database-id YOUR_DATABASE_ID
```

[Notion Integration 토큰](https://www.notion.so/my-integrations)이 필요합니다. `--token`으로 전달하거나 `NOTION_TOKEN` 환경변수를 설정하세요.

## 사용법

```bash
# 기본 추출 (JSON + 본문 포함)
notion-bulk-export --database-id abc123 --token ntn_xxx

# 환경변수로 토큰 설정
export NOTION_TOKEN=ntn_xxx
notion-bulk-export --database-id abc123

# 출력 디렉토리 지정
notion-bulk-export --database-id abc123 --output ./my-export

# JSON + CSV 동시 출력
notion-bulk-export --database-id abc123 --format json csv

# 속성만 추출 (본문 제외, 더 빠름)
notion-bulk-export --database-id abc123 --no-content

# 동시 요청 수 조절 (기본값: 5)
notion-bulk-export --database-id abc123 --concurrency 3
```

## 옵션

| 옵션 | 기본값 | 설명 |
|------|--------|------|
| `--database-id` | *필수* | Notion 데이터베이스 ID (URL에서 확인) |
| `--token` | `$NOTION_TOKEN` | Notion Integration 토큰 |
| `--output` | `./output` | 출력 디렉토리 |
| `--format` | `json` | 출력 형식: `json`, `csv`, 또는 둘 다 |
| `--concurrency` | `5` | 병렬 API 요청 수 |
| `--no-content` | `false` | 본문 제외 (속성만 추출) |

## 출력 형식

### JSON

모든 속성과 전체 본문이 포함됩니다:

```json
{
  "id": "page-uuid",
  "title": "페이지 제목",
  "properties": {
    "상태": "진행 중",
    "태그": ["tag1", "tag2"],
    "생성일": "2025-01-15"
  },
  "content": "# 제목\n\n본문 텍스트...",
  "block_count": 12,
  "created_time": "2025-01-15T10:00:00.000Z",
  "last_edited_time": "2025-02-01T15:30:00.000Z"
}
```

### CSV

모든 속성이 자동 감지되어 컬럼이 됩니다. 본문도 컬럼으로 포함됩니다.

## 체크포인트 & 이어하기

대량 데이터베이스의 경우, 50개마다 진행 상황을 저장합니다. 중간에 중단되어도 (Ctrl+C, 네트워크 오류 등) 같은 명령어를 다시 실행하면 이미 처리된 페이지를 건너뛰고 이어서 진행합니다.

```
$ notion-bulk-export --database-id abc123
[INFO] Fetching page list...
[OK] Total 3094 pages found
[INFO] Resuming from 1250 already processed   # <-- 중단된 지점부터 재개
[INFO] 1844 pages remaining
```

## 성능

3,094개 페이지 Notion 데이터베이스 테스트 결과:

| 방식 | 속도 | 3,094개 소요 시간 |
|------|------|-----------------|
| 순차 API 호출 | ~10개/분 | ~5시간 |
| **notion-bulk-export** (concurrency=5) | ~80개/분 | **~40분** |

## 데이터베이스 ID 확인 방법

1. 브라우저에서 Notion 데이터베이스를 엽니다
2. URL이 다음과 같은 형태입니다: `https://www.notion.so/workspace/DATABASE_ID?v=...`
3. 32자리 ID를 복사합니다 (대시 있어도 없어도 됨)

## Notion 토큰 발급 방법

1. [notion.so/my-integrations](https://www.notion.so/my-integrations)에 접속
2. 새 Integration 생성
3. 토큰 복사 (`ntn_`으로 시작)
4. **중요**: 데이터베이스에 Integration을 연결해야 합니다 (데이터베이스 "..." 메뉴 > "Connections" > Integration 추가)

## 지원하는 속성 타입

모든 Notion 속성 타입을 지원합니다:

title, rich_text, number, checkbox, select, multi_select, status, date, people, files, url, email, phone_number, formula, relation, rollup, created_time, last_edited_time, created_by, last_edited_by

## 다른 도구와 비교

| 도구 | 출력 형식 | 비동기 | 체크포인트 & 이어하기 | 전체 속성 타입 |
|------|----------|-------|---------------------|--------------|
| [notion-exporter](https://pypi.org/project/notion-exporter/) | Markdown | O | X | X |
| [python-notion-exporter](https://github.com/Strvm/python-notion-exporter) | Markdown/HTML/PDF | X | X | X |
| [notion4ever](https://github.com/MerkulovDaniil/notion4ever) | Markdown + HTML | X | X | X |
| [notion-exporter (TS)](https://github.com/yannbolliger/notion-exporter) | Markdown + CSV | X | X | X |
| **notion-bulk-export** | **JSON + CSV** | **O** | **O** | **O** |

**핵심 차이점:**

- **구조화된 데이터 출력**: 다른 도구들은 페이지를 Markdown으로 렌더링하는 데 집중한다. 이 도구는 구조화된 JSON/CSV를 출력하므로 데이터 분석, AI/ML 파이프라인, 마이그레이션에 더 적합하다.
- **체크포인트 & 이어하기**: 다른 도구는 Export 중간 진행 상황을 저장하지 않는다. 3,000개 페이지 중 2,500개째에서 중단되면, 이 도구는 처음부터 다시 시작하지 않고 이어서 진행한다.
- **데이터베이스 특화**: 대부분의 도구는 페이지 트리를 탐색해서 내보낸다. 이 도구는 Notion 데이터베이스 레코드를 모든 속성과 함께 추출하도록 설계되었다.

## 요구 사항

- Python 3.10+
- 대상 데이터베이스에 접근 권한이 있는 Notion Integration 토큰

## 라이선스

MIT
