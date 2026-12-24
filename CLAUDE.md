# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 파일 구조

단일 HTML 파일 (`공모결과정리도구.html`, ~2700줄). 외부 서버 없음. GitHub Pages로 배포.

- **GitHub 저장소**: `https://github.com/kyuri27/scorer-tools.git`
- **배포 URL**: `https://kyuri27.github.io/scorer-tools/공모결과정리도구.html`
- **로컬 작업 경로**: `/Users/kyurikim/Desktop/스코어러 데이터/scorer-tools/`

커밋/푸시:
```bash
cd "/Users/kyurikim/Desktop/스코어러 데이터/scorer-tools"
git add 공모결과정리도구.html CLAUDE.md
git commit -m "..."
git push origin main
```
(push 시 CLAUDE.md도 반드시 함께 업데이트·커밋)

## 라이브러리 (모두 인라인 번들)

- **PDF.js** — PDF → 이미지 변환 (페이지 렌더링)
- **pdf-lib** — PDF 병합 (결과 파일 합본)
- **JSZip** — ZIP 생성 (현재 미사용, 순수 JS buildZip으로 대체됨)
- **ExcelJS 4.4.0** (cdnjs) — 결과 엑셀(.xlsx) 합본 (`mergeXlsxFiles`)
- **Google Gemini API** — PDF/이미지 분석 (REST 호출, 키는 localStorage에 저장)

## 지원 파일 타입

| 타입 | 확장자 | Gemini 분석 | 이름 변경 | 비고 |
|------|--------|------------|----------|------|
| pdf | .pdf | ✅ | ✅ | 결과 파일끼리 접두사별 병합 |
| image | .png .jpg .jpeg .webp | ✅ | ✅ | 수상작 이미지 매핑 |
| hwp | .hwp .hwpx | ❌ | ✅ | 개별 이름 변경만 |
| excel | .xlsx .xls | ❌ | ✅ | 결과 .xlsx는 접두사별 합본(파일마다 시트), .xls·공고 엑셀은 이름 변경만 |
| zip | .zip | ❌ | ✅ | 개별 이름 변경만 |
| other | 그 외 전부 (.docx .doc .txt 등) | ❌ | ✅ | 개별 이름 변경만, 원본 확장자 유지 (업로드 `accept` 제한 없음) |

**공고 파일은 PDF 포함 모두 병합하지 않고 파일별 개별 이름 변경.**

## 핵심 아키텍처

### 전역 상태
```
seumterData              — 세움터 JSON에서 파싱한 공모 정보 (module-level let, NOT window._seumterData)
window._currentData      — 분석 결과 (renderSummary/downloadAwardsTxt 등에서 참조)
window._judgesData       — 렌더링된 심사위원 배열 (드래그 순서 변경 시 업데이트)
window._judgesSaved      — 변경사항 저장된 심사위원 배열 (renderSummary 재호출 시 복원)
window._awardsSaved      — 변경사항 저장된 수상작 배열 (renderSummary 재호출 시 복원)
window._awardLabelOverrides  — 정리명 수동 변경 { idx: '변경된라벨' }
window._processedUploadFiles — renderDownloads에서 처리된 결과 파일 (공모 결과 입력하기용)
window._processedNoticeFiles — 처리된 공고 파일 (공모 정보 입력하기용)
noticeFiles / resultFiles    — 업로드된 파일 배열 (ArrayBuffer 포함)
```

**중요**: `resetAll()`은 위 변수를 모두 초기화해야 함. `seumterData`는 반드시 `seumterData = null` (window 아님).

### 주요 함수 흐름

**`applySeumterJSON()`**
- 세움터 JSON 파싱 → `cleanNamesInData()` 적용 → `seumterData` 저장
- 공모명을 `manualCompetitionName` 입력란에 자동 채움
- 적용 성공 후 `seumterJsonInput` textarea를 즉시 비움 — base64 이미지 포함 시 수MB가 돼 페이지 전체가 느려지는 문제 방지

**`runAnalysis()`**
- Gemini 분석 실행. `seumterData`만 있고 파일 없어도 동작 (이름 변경만)
- `judges_planned`가 없으면 공고 파일도 Gemini에 전송해 심사위원 추출
- 결과를 세움터 데이터와 병합 후 `renderSummary()` 호출
- 503 에러 시 지수 백오프 자동 재시도 (10s→20s→40s→80s, 최대 4회)

**`renderSummary(s)`**
- 수상작 표시 조건: `hasResultFiles = resultFiles.some(f => f.type === 'pdf' || f.type === 'image')` — HWP·Excel·ZIP만 있으면 미표시
- 수상작: `manualAwards || (hasResultFiles ? s.awards : null) || []`
- 심사위원: PDF 추출 순서 우선 → 세움터 순서
- 심사위원 기본 참석 상태: PDF 결과 파일 있으면 PDF 기준, 없으면 전원 '참석'
- 수상작 정리명: input 직접 편집 → `updateAwardLabel(idx, val)` → `window._awardLabelOverrides[idx]`

**`renderDownloads(data)`**
- 날짜: 수동 입력란(`manualNoticeDate`, `manualAnnounceDate`)을 DOM에서 직접 읽어 JSON 날짜보다 우선 적용
- 공고 파일: 파일별 개별 이름 변경 (병합 없음)
- 결과 파일: 같은 접두사끼리 PDF 병합
- 파일명 규칙: `{접두사}_{공모명}_{날짜}.pdf`

### 심사위원

**타입**: `'본'` (본위원·외부위원·내부위원 등 전부) / `'예비'` 두 가지만
```javascript
function normalizeJudgeType(type) {
  if (!type) return '본';
  if (type.includes('예비')) return '예비';
  return '본';
}
```

**`judges_attended`**: `{name: string, org: string}[]` 객체 배열 (문자열 아님)

**순서 우선순위**: PDF 문서 등장 순서 > 세움터 JSON 순서. 예비위원은 항상 마지막.

**수동 편집**: drag-and-drop 순서 변경, 타입 토글(본/예비), 삭제(✕), 추가(＋). "변경사항 저장" 클릭 시 `window._judgesSaved`에 보존.

### 수상작

**공동응모**: `office` 필드에 `+` 구분자로 연결 (예: `"건축사사무소A+건축사사무소B"`). Gemini 프롬프트에 "같은 행에 업체명이 두 줄 이상이면 전부 `+`로 연결, 첫 줄만 가져오지 말 것" 명시.

**이미지 파일명 자동 파싱**: `{awardType}{rank?}_{num}.ext` 패턴 인식 (예: `가작1_18.jpg`, `당선작_3.jpg`, `2등작_22.jpg`). awards가 없거나 매칭 실패 시 파일명으로 자동 생성.
```javascript
function parseAwardFromFilename(nameNoExt) {
  const m = nameNoExt.match(/^([가-힣\d]+?)(\d+)?_(\d+)$/);  // \d 포함 — 2등작·3등작 등 숫자 시작 타입 지원
  if (!m) return null;
  return { awardType: m[1], pdfRank: m[2] ? parseInt(m[2]) : null, num: m[3] };
}
```

**결과 파일 이미지 → 수상작 매칭** (`renderDownloads` 내 `matchAwardByName`):
1. 파일명에 참가번호 붙은 정리명(`가작1_18`, `_` 포함)이 있으면 그 수상작에 직접 연결 (사용자 수정 정리명 포함)
2. 파일명에 구분명이 있으면 해당 구분으로 분류 (긴 구분명 우선: 최우수작 ≠ 우수작). 같은 구분 이미지끼리 **파일명 숫자 오름차순** 정렬 후 그 구분의 수상작 1, 2, 3…에 순서대로 배정 — 숫자 값 자체는 무시 (예: `기타입상작2위·3위·4위` → `기타입상작1·2·3`)
3. 이름 매칭 실패 파일만 `parseAwardFromFilename` → 그래도 없으면 이미지 없는 수상작에 순서대로
- 파일명으로 올린 이미지는 PDF 추출 이미지보다 우선. `extractPdfAwardImages`는 PDF가 아닌 파일 건너뜀

**입력용 정리명 변환**: `buildAwardLabel` → `normalizeAwardRankText`가 `1위`·`1등` → `1순위` (11위 등은 유지). 입력 텍스트·이미지 파일명·수상작 txt에 적용, 화면 표 표시는 원문 유지

**순서 변경**: 왼쪽 ⠿ 칸을 드래그 → `moveAward(from, to)`. `_awardLabelOverrides`와 `_awardsSaved`는 순번 기준이라 함께 재정렬. 직접 입력 수상작은 입력값이 같으면(`_manualAwardsText`) 다시 파싱하지 않고 기존 배열 재사용.

**수동 편집**: 구분·정리명·설계사무소·대표설계자 모두 inline input. `runAnalysis` 시작 시 `_awardsSaved`·`_awardLabelOverrides` 초기화 (이전 공모 이미지가 인덱스 순서로 복원되는 문제 방지). 추가(＋)/삭제(✕). "변경사항 저장" → `window._awardsSaved`.

### 파일명 생성

```javascript
const NOTICE_KEYWORDS = ['과업지시서', '과업설명서', '과업내용서', '지침서', '공고문', '제안서'];
const RESULT_KEYWORDS = ['심사의결서', '평가사유서', '투표결과', '심사결과', '결과공고', '심사위원명단', '심사표', '평가표', '집계표', '입상작', '당선작'];
```
- `extractNoticePrefix` / `extractResultPrefix` → 키워드 매칭 후 접두사 추출
- 키워드 매칭은 **공백 제거 후 비교** (`cleanedNoSpace`) — "결선작 선정투표 결과"처럼 공백이 있어도 '투표결과' 키워드로 그룹화됨
- 공고 파일: `공고문`·`공고서`는 키워드보다 먼저 `공고문`으로 통일. 키워드가 없고 `공고`만 있어도 `공고문` (`결과공고` 제외)
- `[붙임N]` 패턴 파일명에서 제거
- 파일명 앞 번호 제거 (`stripLeadingNumber`): `2. `, `01_`, `(3)`, `①`, `가.` 등 — `1차`, `2026` 처럼 구분자 없는 숫자는 유지
- 원본 파일명의 `+`·`＋`는 공백으로 변환 (`stripLeadingNumber`에서 처리). 공모명 직접 입력값은 그대로 둠
- 날짜 입력: `manualNoticeDate`/`manualAnnounceDate` DOM 직접 읽음 (JSON보다 항상 우선)

**결과 엑셀 합본** (`mergeXlsxFiles`): 결과 `.xlsx`도 `groupFiles`로 PDF와 같은 접두사 그룹핑 → 그룹당 `{prefix}_{공모명}_{날짜}.xlsx` 하나.
- 원본 파일마다 시트 1개, 시트명 = 원본 파일명(`[붙임N]` 제거). 원본에 시트가 여러 개면 `파일명_시트명`. 31자 제한·금지문자 제거·중복 시 `(2)`
- 값·수식(결과값 포함)·셀 서식·병합·열 너비·행 높이·숨김 유지. 시트 내 이미지/차트는 복사 안 됨
- 그룹에 1개뿐이면 원본 그대로 이름만 변경. 합본 실패 시 경고 + 파일별 이름 변경(`_1`, `_2`)으로 대체
- `.xls`는 ExcelJS 미지원 → 합본 없이 이름 변경만

**결과 파일 병합 순서**: 같은 그룹 내에서 `당선작 > 결선작 > 입선작 > 입상작` 우선순위 후 가나다순
```javascript
const MERGE_ORDER = ['당선작', '결선작', '입선작', '입상작'];
```

### 데이터 정제 규칙

**`cleanNamesInData()`** — `applySeumterJSON` 시 적용
- 사람 이름 띄어쓰기 제거 (`cleanPersonName`)
- 심사위원 타입 정규화 → `normalizeJudgeType`
- 설계사무소명에서 `[단독응모]` 제거

**`cleanCompetitionName(raw)`**
- 제거 suffix: `'건축설계용역 일반', '건축설계용역', '설계용역', '용역', '건립', '설계공모', '제안공모', '현상공모', '지명공모', '설계경기', '공모', '사업'`
- 지역명 자동 추출 (`extractRegionPrefix`): `전라남도 → 전남` 등 17개 광역시도 매핑

**`getCleanCompetitionName(data)`**
- `manualCompetitionName` 수동 입력 시 `cleanCompetitionName` 적용 안 함 (입력값 그대로 반환)
- JSON 공모명에만 `cleanCompetitionName` 적용
- `renderSummary`, `renderDownloads`, `downloadAwardsTxt`, ZIP 다운로드 등 공모명 사용하는 모든 곳에서 `cleanCompetitionName(getCompetitionName(...))` 대신 이 함수 사용

**`fuzzyMatchName(seumterName, pdfName)`**
- 심사위원 이름 매칭: 양쪽 모두 2글자 이상이고 두 번째 글자까지 같으면 동일인으로 처리

### seumterData JSON 형식

```json
{
  "competitionName": "공모명",
  "build": "건립사업명(선택)",
  "location": "전라남도 여수시",
  "noticeDate": "20240101",
  "announceDate": "20240301",
  "resultNoticeUrl": "https://...",
  "judges_planned": [{"name": "홍길동", "type": "외부"}],
  "judges_attended": [{"name": "홍길동", "org": "소속기관"}],
  "chairperson": "홍길동",
  "awards": [
    {
      "awardType": "당선작",
      "office": "건축사사무소A+건축사사무소B",
      "designer": "홍길동+김길동",
      "imgSrc": "https://..."
    }
  ]
}
```
- 미지정 심사위원(`name.includes('미지정')`)은 렌더링 시 자동 제외
- `judges_attended`는 `{name, org}` 객체 배열 (문자열 아님)

### 수동 입력 필드 목록 (2번 섹션)

| 필드 ID | 설명 | 우선순위 |
|---------|------|---------|
| `manualCompetitionName` | 공모명 직접 입력 | JSON보다 우선, `cleanCompetitionName` 미적용 |
| `manualJudgesInput` | 심사위원 직접 입력 | JSON보다 우선 |
| `manualAwardsInput` | 수상작 직접 입력 | JSON보다 우선 |
| `manualAgency` | 발주처 직접 입력 | JSON보다 우선 |
| `manualNoticeDate` | 공고일시 (YYYY.MM.DD) | JSON보다 우선, 파일명에 반영 |
| `manualAnnounceDate` | 당선작 발표일 (YYYY.MM.DD) | JSON보다 우선, 파일명에 반영 |
| `manualResultNoticeUrl` | 심사결과 확인 URL | JSON보다 우선, runAwardInput result_url에 반영 |
| `competitionIdInput` | 스코어러 공모전 ID | scorer.co.kr admin 연동 |

`resetAll()` 시 위 모든 필드 초기화됨 (`manualFields` 배열).

**심사위원 직접 입력 파싱 지원 형식**:
- `본위원, 이름, 소속` / `외부, 이름, 소속` / `예비위원(순번1), 이름, 소속`
- `이름: 소속` (콜론 형식) / 탭 구분 형식
- `예비위원(순번N)` 패턴 — 괄호 내용 있어도 정상 파싱됨

### 외부 연동
- **공모 결과 입력하기** (`runAwardInput`): 로컬 HTTP 서버 `localhost:8765`로 수상작 데이터 전송. `result_url`에 `manualResultNoticeUrl` 우선 적용
- **공모 정보 입력하기** (`runCompetitionInput`): 같은 포트로 공고 파일 + 공모 정보 전송
- **세움터 프록시** (`세움터_proxy.js`): `localhost:3456`에서 세움터 API 세션 쿠키 자동 처리

### 알려진 주의사항

- **GitHub Pages 캐시**: 푸시 후 5~10분 지나야 반영. 로컬 파일로 먼저 테스트 권장. 급하면 시크릿 창 사용.
- **대용량 JSON**: 크롬 확장의 JSON에 base64 이미지 포함 시 수MB. `applySeumterJSON` 성공 시 textarea 자동 비움으로 성능 문제 해결됨.

### 디버그 로그
line ~831에 임시 디버그 로그 남아있음:
```javascript
logProgress(`[dbg] noticeFiles=${noticeFiles.length}, ...`);
```
