# DeskNexus

**일정부터 방송 관리까지, 하나의 Windows 데스크톱 프로그램.**

[![Download](https://img.shields.io/badge/Download-Latest%20Release-2563eb?style=for-the-badge&logo=github)](https://github.com/OhSeungHyun12/DeskNexus-Distribution/releases/latest)

[전체 버전 및 변경 내역](https://github.com/OhSeungHyun12/DeskNexus-Distribution/releases)

## 프로그램 소개

DeskNexus는 일상 업무, 학습, 일정 및 방송 관리를 한 곳에서 처리할 수 있는 데스크톱 통합 관리 프로그램입니다.

| 기능 | 설명 |
| --- | --- |
| 메모 · 일정 | 메모 작성, 캘린더 일정 및 알람 관리 |
| 작업 목록 | 우선순위 설정 및 완료 상태 관리 |
| 알람 · 타이머 | 예약 알림, 반복 알람, 집중 시간 측정 |
| 음성 안내 | Windows 기본 음성 및 선택형 AI 음성팩 |
| 방송 관리 | 방송 일정 작성 및 자동 편성 |
| 화면 출력 | 독립 위젯, 이미지 출력 및 OBS 창 캡처 연동 |
| 디자인 · 프리셋 | 공통 디자인 설정 및 작업 공간 배치 저장 |

## 다운로드 및 설치

1. 상단 **Download** 또는 [Releases](https://github.com/OhSeungHyun12/DeskNexus-Distribution/releases)로 이동합니다.
2. 릴리스 하단 **Assets**에서 원하는 배포 파일을 다운로드합니다.
3. ZIP 파일을 모두 압축 해제합니다.

| 배포 파일 | 사용 방법 |
| --- | --- |
| Installer (ZIP) | 압축 해제 후 Setup.exe 실행 |
| Portable (ZIP) | 압축 해제 후 DeskNexus.exe 실행. 내부 라이브러리 폴더도 함께 유지 |
| User Guide (PDF) | 설치, 삭제 및 상세 기능 안내 |
| Test Report (제공되는 경우) | 해당 버전의 검증 결과 |

GitHub에서 자동 생성하는 **Source code (zip/tar.gz)** 는 프로그램 실행 파일이 아닙니다.

**지원 환경:** Windows 10 / 11, x64. 기본 기능 사용을 위한 별도 Python 설치는 필요하지 않습니다. 선택형 AI 음성 기능에는 추가 실행 환경 및 음성팩이 필요할 수 있습니다.

## 업데이트 및 삭제

- 업데이트 전 프로그램을 완전히 종료하고 최신 설치 파일을 실행합니다.
- 무설치 버전은 새 폴더에 압축을 해제하여 실행합니다.
- 사용자 데이터는 기본적으로 `%USERPROFILE%\.desknexus` 에 저장됩니다. 중요한 데이터는 프로그램을 종료한 뒤 해당 폴더를 별도로 백업하십시오.
- 설치 버전은 Windows 설정 → 앱 → 설치된 앱 → DeskNexus에서 제거할 수 있습니다.
- v0.3.34부터 제공되는 완전 제거 옵션은 사용자 데이터까지 영구 삭제하도록 설계되었습니다. 데이터가 필요한 경우 일반 제거를 선택하십시오. 버전별 상세 안내는 함께 제공되는 설명서를 참고하십시오.

## 문의 및 오류 제보

[Issues](https://github.com/OhSeungHyun12/DeskNexus-Distribution/issues)에서 프로그램 버전, Windows 버전, 오류 발생 과정 및 관련 화면을 알려주시면 문제 확인에 도움이 됩니다. 개인정보나 저장 데이터, 민감한 로그는 공개 게시하지 마십시오.

## 배포 안내

이 저장소는 DeskNexus의 공개 배포 전용 저장소입니다. 개발 소스코드는 포함하지 않습니다. 공개 다운로드는 소스코드에 대한 오픈소스 라이선스 부여를 의미하지 않습니다. 포함된 제3자 구성요소에는 각각의 라이선스가 적용됩니다.
