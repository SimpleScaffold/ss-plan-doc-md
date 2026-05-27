# 외부 API 상세 템플릿

> EXT-API별 상세 스펙 — 복사해 `EXT-API-01.md` 등으로 저장

[← 외부 연동](README.md) · [← 공통](../README.md)

---

## 작성 가이드

- Rate limit, timeout, retry, circuit breaker 정책을 포함합니다.
- PII/민감 데이터 전송 필드와 마스킹 규칙을 적습니다.

---

## 작성란

## EXT-API-01: [제공자 / API명]

### 개요

| 항목 | 내용 |
|------|------|
| Base URL | |
| 인증 | API Key / OAuth2 / mTLS |
| 공식 문서 | |

### 사용 목적·호출 시점


### Request / Response 요약

**Request**

| 필드 | 타입 | 필수 | PII |
|------|------|------|-----|

**Response**

| 필드 | 타입 | 설명 |
|------|------|------|

### 운영 정책

| 항목 | 값 |
|------|-----|
| Timeout | |
| Retry | |
| Rate limit | |
| Circuit breaker | |
| Fallback | |

### 비용·Quota


### 보안·컴플라이ance

- PII 전송:
- 로그 마스킹:

---

## 완료 체크리스트

- [ ] 인증·timeout·retry가 정의되었다
- [ ] Fallback이 있다 (필요 시)
