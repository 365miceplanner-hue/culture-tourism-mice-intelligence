# 문화·예술·관광·MICE 인텔리전스 (Culture · Arts · Tourism · MICE Intelligence)

**전국 문화·예술·관광·MICE 실무자 데일리 브리프** — Google Alerts로 매일 수신되는 문화·예술·관광·MICE 뉴스를 읽기 전용으로 모아 중복을 걷어내고, 4개 축으로 정리해 한 화면에 올리는 정적 웹 포털입니다.

- 라이브 사이트: https://365miceplanner-hue.github.io/culture-tourism-mice-intelligence/
- 발행인 **KAIROS** · 《문화재단 사람들》
- 이번 호: **VOL. 01 · 2026.12.23** — [주간 브리프 PDF (2쪽)](briefs/2026-12-23-vol01.pdf)

## 4개 축

| 축 | 영역 |
|---|---|
| A `문화·예술` | 전국 문화재단·문예회관·공연장, 공연·전시·미술·음악·연극·무용·예술지원 |
| C `관광` | 관광 트렌드, 축제, 호텔·리조트, 항공·교통 |
| B `MICE` | 국제회의 유치, 컨벤션센터, 복합리조트·venue |
| D `지역·정책` | 김포·경기서북부·인천 중심 지역·정책 이슈 |

## 이번 호(VOL. 01) 숫자

- Google Alerts 150통 (키워드 54종, 2026-12-22 06:48 ~ 12-23 13:19 KST)
- 원문 456건 → 중복 73건 제거 → 고유 원문 383건 → 4개 축 36건 선별 (축별 9건)

## 저장소 구성

```
index.html            데일리 포털 (단일 파일, Pretendard 서브셋 woff2 내장)
data_articles.json    선별 기사 36건 (axis·title·source·date·time·url·summary·tags)
briefs/
  2026-12-23-vol01.pdf        VOL. 01 주간 브리프 (A4 2쪽, Pretendard 임베드)
assets/og_cover.png   소셜 공유 커버 (1640×924)
assets/banner_axis_{a,b,c,d}.webp  4개 축 상단 와이드 배너 (1200×320, WebP, lazy-load)
assets/top3_{1,2,3}.webp           TOP 3 카드 대표 이미지 (640×360, WebP, lazy-load)
assets/relocation_20261223_p3.webp  특집 · 제2차 공공기관 지방이전 지역별 배치 인포그래픽 (1200×1719, WebP, lazy-load)
foundations/          전국 문화·관광재단 공개 DB 171곳 (정적 1파일 대시보드)
treasures/            데이터 보물함 6곳 — 실측 KPI 카드 · ‘오늘 쓸 근거 vs 다음 달 트렌드’ 비교 · 카드뉴스 10장 갤러리 (index.html · data.json · slides/)
archive/              지난 호 아카이브 — VOL. 01~ 누적 선별 기사(호수별·4축별·키워드 검색, 호수별 PDF 링크). index.html · archive.json
data/archive/         일자별 선별 기사 원본 JSON (<YYYY-MM-DD>.json = VOL. NN)
robots.txt · sitemap.xml
```

- 대표 이미지 7장은 전부 AI 생성 이미지(저작권 이슈 없음)이며, `build_portal.py`는 `assets/`에 파일이 있을 때만 `<img>`를 출력합니다.

## 매일 자동 갱신

운영 스크립트는 발행 환경 `work/intelligence-hub/update_daily.py`에 있습니다.

```
[매일]
① Gmail Google Alerts 읽기 전용 수집 (gog --readonly gmail messages search, --include-body)
② 파싱: 제목 · 언론사 · 원문 URL · 발행시각 · 스니펫
③ 정제: URL 정규화 중복 제거 → 노이즈 제외 → 4개 축 분류 → 축별 9건 선별
④ 포털 재빌드 (build_portal.py → embed_portal_fonts.py → index.html → build_archive.py → archive/index.html)
⑤ 이 저장소에 commit & push → GitHub Pages 자동 반영
[매주 월요일]
⑥ 주간 브리프 PDF 2쪽 생성 (make_brief_pdf.py) → briefs/YYYY-MM-DD-vol01.pdf 게시
```

- Gmail은 **읽기 전용**(`--readonly`)으로만 접근하며 메시지를 삭제·수정·라벨 변경하지 않습니다.
- 데이터 취급 원칙: 개인정보(이메일·전화번호·주소) 0건, 비공개 내부자료 0건, 일부 지자체 시설의 정량 수치는 선별 단계에서 제외. 기사 제목·요약의 저작권은 각 언론사에 있으며 모든 카드에 원문 링크를 표기합니다.

## 수동 재빌드 (발행 환경)

```bash
cd work/intelligence-hub
python3 build_portal.py            # data_articles.json + top3.json + issue.json -> index.template.html
python3 embed_portal_fonts.py      # Pretendard 서브셋 woff2 내장 -> index.html
python3 build_archive.py           # data/archive/*.json 전체 -> archive.json + archive.html (지난 호 아카이브)
python3 build_brief.py             # brief.template.html
LD_LIBRARY_PATH=/workspace/.libs/usr/lib/x86_64-linux-gnu:/workspace/.libs/lib/x86_64-linux-gnu \
  FONTCONFIG_FILE=/workspace/fonts/fonts-brief.conf python3 make_brief_pdf.py
python3 publish_site.py            # site/ 로 동기화 + commit + push
python3 update_treasures.py --push # 데이터 보물함 6곳: 한국은행 스냅샷 실측 + 6곳 연결 점검 → treasures/ 재빌드·커밋·푸시
```
