# 한샘 노바 컴퍼니 — 공식 홈페이지

프리미엄 리모델링 · 미담 컴퍼니 세라믹 12T 상판

- 공개 주소: https://ggjo1209-ux.github.io/
- 호스팅: GitHub Pages (main 브랜치 / 루트, HTTPS 자동)
- 문의: 010-4431-0323 (전화 · 문자 · 카카오톡 1:1)

## 구조

| 경로 | 내용 |
| --- | --- |
| `index.html` | 홈페이지 전체 (CSS·JS 인라인, 단일 파일) |
| `assets/` | 시공 사진 18장 + `og-cover.jpg` (카카오톡·블로그 공유 미리보기 카드) |
| `404.html` | 없는 주소로 들어왔을 때 안내 페이지 |

## 수정 방법

이 저장소는 **자동 생성 결과물**입니다. 원본은 Pickle 미니앱
(`mini-apps/midam-homepage/index.html`)이고, 아래 스크립트가 공개 웹용 변환을 거쳐 이 폴더로 내보냅니다.

```bash
python3 web-deploy/sync-hanssem-nova.py
```

변환 내용

1. 미니앱 전용 `prompt:` 링크 → 문자(`sms:`)·복사·전화가 되는 상담 문의 시트(`#inq`)
2. OpenGraph · Twitter 카드 · canonical · JSON-LD(사업자 정보) · 파비콘 추가
3. Hahmlet · Bodoni Moda · Pretendard 웹폰트 로드
4. 미니앱 미리보기용 Q&A 안내문 → 공개 사이트용 안내문

이후 반영:

```bash
cd web-deploy/hanssem-nova
git add -A && git commit -m "홈페이지 수정" && git push
```

푸시 후 1분 안에 GitHub Pages가 자동으로 재배포합니다.
