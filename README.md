# ss-plan-doc-md

기획·디자인·개발 문서를 **역할별** Markdown 템플릿으로 제공합니다.

## 역할별 템플릿

| 역할 | 폴더 | 포함 문서 |
|------|------|-----------|
| **기획 · PM** | [`templates/01-기획/`](templates/01-기획/README.md) | **아이디어회의**, 간단기획, 기획서, 제안서, 발표자료 |
| **디자이너** | [`templates/02-디자인/`](templates/02-디자인/README.md) | 디자인 원칙, 시스템, 컴포넌트, Figma |
| **개발 · 공통** | [`templates/03-개발/01-공통/`](templates/03-개발/01-공통/README.md) | 기능정의서, **외부 API·데이터**, 변경이력 |
| **프론트엔드** | [`templates/03-개발/02-프론트엔드/`](templates/03-개발/02-프론트엔드/README.md) | 화면정의서, 컴포넌트, API 연동 |
| **백엔드** | [`templates/03-개발/03-백엔드/`](templates/03-개발/03-백엔드/README.md) | API정의서, 서비스, DB |
| **AI** | [`templates/03-개발/04-AI/`](templates/03-개발/04-AI/README.md) | 모델, 프롬프트, 평가 |
| **데이터** | [`templates/03-개발/05-데이터/`](templates/03-개발/05-데이터/README.md) | 데이터 모델, ETL, 품질 |
| **전 팀 (PM)** | [`templates/00-팀-일정-할일-추적/`](templates/00-팀-일정-할일-추적/README.md) | 할일·일정·마일스톤 **폴더 구조** 종합 추적 |
| **전 팀 (PM)** | [`templates/회의록/`](templates/회의록/README.md) | 원본 txt 보관 · **날짜별** 회의 정리 |

전체 목차: [`templates/README.md`](templates/README.md)

## 구조

```
templates/
  00-팀-일정-할일-추적/   # 전 팀 할일·일정 (폴더 구조)
  회의록/                  # 원본 txt · 날짜별 회의 정리
  01-기획/                 # PM · 기획자 (아이디어회의 · 기획서 · 제안서 등)
  02-디자인/               # 디자이너
  03-개발/                 # 공통 · FE · BE · AI · 데이터
```

## 사용 방법

### 역할별 복사

```bash
mkdir -p plans/2026-05-프로젝트명

# 기획자
cp -r templates/01-기획 plans/2026-05-프로젝트명/

# 디자이너
cp -r templates/02-디자인 plans/2026-05-프로젝트명/

# 프론트엔드
cp -r templates/03-개발/01-공통 templates/03-개발/02-프론트엔드 plans/2026-05-프로젝트명/03-개발/

# 백엔드
cp -r templates/03-개발/01-공통 templates/03-개발/03-백엔드 plans/2026-05-프로젝트명/03-개발/
```

### 전체 복사

```bash
mkdir -p plans/2026-05-프로젝트명
cp -r templates/00-팀-일정-할일-추적 templates/회의록 plans/2026-05-프로젝트명/
cp -r templates/01-기획 templates/02-디자인 templates/03-개발 plans/2026-05-프로젝트명/
```

## 문서 흐름

```mermaid
flowchart LR
  idea[아이디어회의] --> brief[간단기획]
  idea --> planDoc[기획서]
  brief --> planDoc
  planDoc --> design[디자인]
  planDoc --> dev_common[개발_공통]
  dev_common --> fe[프론트엔드]
  dev_common --> be[백엔드]
  dev_common --> ai[AI]
  dev_common --> data[데이터]
  design --> fe
  be --> fe
  be --> data
```

1. **아이디어회의** — 마인드맵·후보·Go/Hold/Drop 선정
2. **기획** — 요구사항·UX 플로우·기술 검토 확정
3. **디자인** — Figma·디자인 시스템 산출
4. **개발/공통** — 기능정의서 작성
5. **역할별 개발** — 화면/API/모델/데이터 문서로 핸드오프

각 폴더의 `README.md`에서 해당 역할의 목차와 작성 순서를 확인하세요.
