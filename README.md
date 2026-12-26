# NEON ALARM PWA

## 배포
- 저장소 루트에 index.html, manifest.json, service-worker.js, icon.svg가 있습니다.
- GitHub Pages는 Settings > Pages > Build and deployment > Deploy from a branch > main > /(root) > Save로 켭니다.
- 배포 후 HTTPS 주소로 접속해 설치할 수 있습니다.

## 기능
- 기본 10분 카운트다운, 일시정지/재개/초기화, 분 단위 조절 및 직접 입력
- 6개 내장 합성음 프리셋
- 사용자 오디오 파일 미리듣기
- 음량, 반복 횟수, 페이드 인 조절
- 설치 가능한 PWA, 오프라인 캐시, 알림 권한 요청

## 제한
웹 브라우저의 타이머와 Web Audio는 페이지가 종료되거나 OS가 브라우저를 중단하면 계속 실행된다고 보장할 수 없습니다. 서비스 워커는 임의의 시간 동안 깨어 있거나 알람 소리를 재생하는 백그라운드 프로세스가 아닙니다. 기기 기본 알람을 대체하지 않습니다.