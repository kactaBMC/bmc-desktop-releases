# BMC Desktop — 배포 저장소

이 저장소는 **BMC Desktop(기업진단 작성 프로그램)의 설치 파일과 자동업데이트 정보 전용** 공개 저장소입니다.

- 소스 코드는 이 저장소에 없습니다. 비공개 소스 저장소에서 관리합니다.
- 설치 파일은 [Releases](../../releases/latest)에서 내려받습니다.

## 배포 파일

각 버전 `X.Y.Z` Release에는 다음 파일이 들어 있습니다.

| 파일 | 용도 |
|---|---|
| `BmcDesktop-X.Y.Z-win-x64-setup.exe` | 설치 파일 겸 업데이트 파일 (Windows x64) |
| `BmcDesktop-X.Y.Z-win-x64-setup.exe.blockmap` | 차등 업데이트(바뀐 부분만 받기) 정보 |
| `latest.yml` | 자동업데이트 정보 |

설치 파일은 최신 포함 3개 버전만 남깁니다. 지난 버전의 blockmap은 차등 업데이트를 위해 남겨 둡니다.

## 자동업데이트

설치된 앱은 electron-updater(github provider)로 이 저장소의 최신 Release를 확인합니다.
공개 저장소이므로 앱에 GitHub 토큰을 넣지 않습니다.

## 이 저장소에 넣지 않는 것

소스 코드, 환경설정 파일, DB, 토큰·비밀키, 테스트 산출물은 이 저장소에 두지 않습니다.
검증을 통과한 설치 파일과 업데이트 정보만 Release로 게시합니다.
