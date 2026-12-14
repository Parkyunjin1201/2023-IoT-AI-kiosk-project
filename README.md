# IoT를 이용한 산업용 AI 키오스크

카메라로 추정한 나이에 따라 화면 글자 크기를 조절하고, 메뉴 버튼 또는 한국어 음성으로 주문할 수 있는 Java 키오스크입니다. 2023년 ICT 이브와 공모전에서 동상을 수상한 팀 프로젝트입니다.

## 주요 기능

- **연령에 따른 화면 조정** — 웹캠 영상을 수집하고 외부 Python 스크립트를 호출합니다. Java 화면은 스크립트가 반환한 추정 나이를 받아 글자 크기를 조절합니다.
- **한국어 음성 주문** — Google Cloud Speech-to-Text로 마이크 입력을 텍스트로 변환하고, 인식한 텍스트와 등록 메뉴명을 대조해 주문 목록에 추가합니다. Dialogflow로 사용자 발화에 대한 응답을 처리하고, Text-to-Speech로 음성 안내를 제공합니다.
- **메뉴 조회 및 주문 내역 저장** — Swing 화면에서 메뉴를 선택하거나 주문 목록에서 항목을 삭제할 수 있습니다. 주문을 확정하면 JDBC를 통해 MySQL에 주문 번호와 품목별 내역을 저장합니다. 코드에서 결제 버튼과 음성 결제 명령은 주문 확정 및 저장을 실행합니다.

## 담당 역할

- **박윤진 | 팀장** — Java Swing 기반 음성 주문 UI/UX 및 GUI 개발, Java 화면과 카메라 및 연령 인식 기능 연동, MySQL 데이터베이스 설계 및 JDBC 연결, 팀 코드 통합
- **김수영** — Python 기반 얼굴 및 연령 인식 스크립트 개발

## 기술 스택

- **애플리케이션** — Java 8, Swing, Eclipse, Maven
- **카메라 및 연령 인식 연동** — Webcam Capture, Xuggler, 외부 Python 스크립트
- **음성 처리** — Google Cloud Speech-to-Text, Dialogflow, Text-to-Speech
- **데이터베이스** — MySQL, JDBC

## 주요 코드

| 파일 | 역할 |
| --- | --- |
| [`View/StartKioskEve.java`](src/main/java/View/StartKioskEve.java) | 시작 화면 및 Java 애플리케이션 진입점 |
| [`View/StartEveCam.java`](src/main/java/View/StartEveCam.java) | 웹캠 영상 수집 및 외부 Python 스크립트 호출 |
| [`View/EveMenuWin.java`](src/main/java/View/EveMenuWin.java) | 글자 크기 조절, 메뉴 표시, 음성 인식 결과 매칭 및 주문 확정 |
| [`View/MenuDAO.java`](src/main/java/View/MenuDAO.java) | MySQL 메뉴 조회, 주문 번호 및 주문 상세 저장 |
| [`View/Listener.java`](src/main/java/View/Listener.java) 및 [`controller/DetectIntentTexts.java`](src/main/java/controller/DetectIntentTexts.java) | 마이크 스트리밍 인식 및 Dialogflow 응답 처리 |
| [`controller/GoTTS.java`](src/main/java/controller/GoTTS.java) | 메뉴 주문 음성 안내 생성 및 재생 |
| [`images/`](images/) | 메뉴 이미지 및 마이크 아이콘 |

## 로컬 실행 환경

이 저장소는 공모전 당시의 Java 소스와 메뉴 리소스를 담고 있습니다. 전체 기능은 아래 외부 구성과 장치가 준비된 환경에서 실행할 수 있습니다.

1. Eclipse에서 **File → Import → Maven → Existing Maven Projects**로 `pom.xml`이 있는 폴더를 가져옵니다. 당시 설정은 Java 8과 Maven 3.5.0 이상을 기준으로 합니다.
2. 소스에서 참조하는 Webcam Capture, Xuggler, JLayer, MySQL Connector/J를 Eclipse의 Java Build Path에 등록합니다. 기존 Eclipse 설정을 가져온 경우 OpenCV 4.8.0과 Webcam Capture 사용자 라이브러리 경로도 점검합니다.
3. MySQL에 `kiosk` 데이터베이스와 메뉴 데이터, `menu`, `orderidx`, `orderdetail` 테이블을 준비합니다. 테이블 생성 SQL과 초기 데이터는 소스에 포함되어 있지 않습니다.
4. Google Cloud 인증을 로컬에서 구성하고 Speech-to-Text, Text-to-Speech, Dialogflow를 설정합니다. 음성 주문에 사용할 Dialogflow 에이전트도 별도로 준비합니다.
5. 마이크와 웹캠을 연결합니다. 연령 추정에 필요한 외부 `facenet-eve.py`를 준비한 뒤 `StartEveCam.java`의 스크립트 경로를 실행 환경에 맞게 설정합니다. Python 스크립트는 현재 소스에 포함되어 있지 않습니다.
6. 프로젝트 루트를 작업 디렉터리로 지정하고 `View.StartKioskEve`를 **Run As → Java Application**으로 실행합니다.

## 참고 문서

- [Google Cloud Speech-to-Text](https://cloud.google.com/speech-to-text/docs)
- [Google Cloud Dialogflow ES](https://cloud.google.com/dialogflow/es/docs)
- [Google Cloud Text-to-Speech](https://cloud.google.com/text-to-speech/docs)
