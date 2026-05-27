# 외부 SDK 목록

> FE에서 로드하는 3rd-party SDK·위젯

[← 외부 연동](README.md) · [← 프론트엔드](../README.md)

---

## 작성 가이드

- CSP, script loader, 버전 고정 정책을 포함합니다.
- 가능하면 **BFF 경유**를 우선 검토하고, FE 직접 사용 사유를 적습니다.

---

## 작성란

| ID | SDK/서비스 | 용도 | 로드 방식 | 버전 | CSP domain | EXT-API ID |
|----|------------|------|-----------|------|------------|------------|
| | Google Maps | 지도 | script | | maps.googleapis.com | |

### 보안

- API Key 노출 방지 (domain restriction):
- Subresource Integrity:

---

## 완료 체크리스트

- [ ] 모든 FE SDK가 등록되었다
- [ ] Key 노출·CSP가 검토되었다
