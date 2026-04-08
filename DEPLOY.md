# Vercel 배포 가이드

## 배포 방법 (로컬 CLI)

```bash
cd /tmp/aip-vercel-temp
vercel --prod
```

## 배포 방법 (GitHub 연결)

1. GitHub에 이 폴더를 푸시
2. Vercel 대시보드에서 GitHub 연결
3. 자동 배포 시작

## 파일 구조

- `index.html` — POC 단일 파일 (Tailwind CDN)
- `vercel.json` — Vercel 라우팅 설정
- `package.json` — 프로젝트 메타데이터

## URL 형식

`aip-이전-결과-보기.vercel.app`
