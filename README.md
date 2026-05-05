# 체중기록 PWA 배포 프로젝트

## 1. Vercel 배포 방법
1. 이 폴더 전체를 GitHub 새 저장소에 업로드합니다.
2. Vercel.com 로그인 후 `New Project`를 누릅니다.
3. GitHub 저장소를 선택합니다.
4. Framework Preset은 `Other` 또는 `Vite`로 둡니다.
5. Build Command는 비워두거나 `npm run build`를 사용합니다.
6. Output Directory는 `.` 로 설정합니다.
7. Deploy를 누릅니다.

배포가 완료되면 `https://프로젝트명.vercel.app` 형태의 PWA 링크가 생깁니다.

## 2. 휴대폰 홈 화면 추가
### Android Chrome
- 배포 링크 접속
- 오른쪽 위 메뉴
- `앱 설치` 또는 `홈 화면에 추가`

### iPhone Safari
- 배포 링크 접속
- 공유 버튼
- `홈 화면에 추가`

## 3. Android APK 변환 순서
PWA 링크가 생긴 다음 진행합니다.

### Bubblewrap 설치
```bash
npm install -g @bubblewrap/cli
```

### 프로젝트 생성
```bash
bubblewrap init --manifest https://YOUR_DOMAIN.vercel.app/manifest.json
```

### 빌드
```bash
bubblewrap build
```

완료 후 `.apk` 또는 `.aab` 파일이 생성됩니다.

## 4. APK 변환 전 필수 확인
- 배포 링크가 HTTPS여야 합니다.
- `manifest.json`이 열려야 합니다.
- 아이콘 192x192, 512x512가 정상 표시되어야 합니다.
- 서비스워커가 등록되어야 합니다.
