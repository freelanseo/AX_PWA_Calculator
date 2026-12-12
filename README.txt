AX PWA 계산기 실습 안내

1. ZIP 압축을 풉니다.
2. 터미널에서 압축을 푼 폴더로 이동합니다.
3. Python이 설치되어 있다면 다음 명령으로 로컬 웹서버를 실행합니다.
   python -m http.server 8000
   (Mac에서는 python3 -m http.server 8000)
4. Chrome 또는 Edge에서 http://localhost:8000 을 엽니다.
5. 브라우저가 지원하면 앱 설치 메뉴로 설치합니다.
6. 최초 접속 및 서비스 워커 캐시 완료 후 오프라인 실행을 확인합니다.

index.html을 직접 더블 클릭하면 화면은 열릴 수 있지만 PWA 서비스 워커는 정상 동작하지 않습니다.
외부 배포 시 HTTPS가 필요합니다.
