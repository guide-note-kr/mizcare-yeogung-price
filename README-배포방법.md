# mizcare-yeogung-price 배포 방법

- GitHub 저장소: https://github.com/guide-note-kr/mizcare-yeogung-price
- GitHub Pages 주소: https://guide-note-kr.github.io/mizcare-yeogung-price/
- 구성: `index.html` 단일 페이지 + `robots.txt` + `sitemap.xml` + `images/yeogung-01~05.webp` + `.nojekyll`

## 푸시

```bash
cd /workspace/work/mizcare-yeogung-price
git add -A
git commit -m "..."
git branch -M main
git remote add origin https://github.com/guide-note-kr/mizcare-yeogung-price.git   # 없을 때만
git push -u origin main
```

## 배포 후 확인

1. `https://guide-note-kr.github.io/mizcare-yeogung-price/` HTTP 200 확인
2. Google Search Console → URL 접두어 속성 `https://guide-note-kr.github.io/mizcare-yeogung-price/` 등록 → 소유권 확인(메타태그 포함됨) → `sitemap.xml` 제출 → 색인 요청
3. 상담 폼: 리플알바 아이프레임(`code=GbV2xIZeTr`)이 페이지 안에서 정상 표시되는지 실제 브라우저로 확인
