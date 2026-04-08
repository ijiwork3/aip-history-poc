# AIP - 이전 결과 보기 POC

단일 파일 POC (HTML + Tailwind CDN)

## 배포 방법

### 방법 1: Vercel CLI (로컬)
```bash
cd /tmp/aip-vercel-temp
npx vercel --prod
```

### 방법 2: GitHub → Vercel 연결
1. GitHub에 저장소 푸시
2. Vercel 대시보드에서 "Add New Project"
3. GitHub 저장소 선택
4. "Deploy" 클릭

### 방법 3: Vercel 대시보드 직접 업로드
1. vercel.com 접속 → 로그인
2. "Add New Project" → "Continue with Git" 또는 "Deploy" 드래그&드롭
3. index.html 업로드

## 프로젝트 정보
- **이름**: aip-이전-결과-보기
- **프레임워크**: 정적 HTML
- **빌드**: 불필요 (CDN 기반)
- **배포 시간**: <1분

## 배포 후 URL
https://aip-이전-결과-보기.vercel.app
