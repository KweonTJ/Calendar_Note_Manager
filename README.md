# Calendar & Note Manager

C 언어와 Windows Console API를 활용하여 연간 달력을 출력하고, 날짜별 일정 및 메모를 등록·조회·삭제할 수 있도록 구현한 콘솔 기반 일정 관리 프로그램(God's Time Table)입니다.

## 1. Project Overview

- **목적:** 달력 조회 및 날짜별 일정·메모 관리
- **개발 언어:** C
- **주요 기술:** Windows Console API, 구조체, 파일 입출력, 날짜 계산
- **데이터 저장:** 로컬 파일 기반 메모 저장
- **실행 환경:** Windows, Visual Studio

## 2. Key Features

- **Calendar**
  - 사용자 입력 연도에 대한 12개월 달력 출력
  - 윤년 및 월별 일수 계산 로직
  - 연도의 첫 요일 계산 및 주 단위 달력 출력
- **Note Management**
  - 날짜(DD/MM)와 메모 입력 및 저장
  - 저장된 메모 전체 조회
  - 메모 번호 선택을 통한 삭제
- **Data Management**
  - 구조체 기반 날짜 및 메모 데이터 관리
  - `fwrite`, `fread` 기반 로컬 파일 입출력
  - 임시 파일을 활용한 선택 메모 삭제 및 데이터 갱신
- **Console Interface**
  - 메뉴 기반 사용자 입력 처리
  - Windows Console API 기반 커서 위치 및 문자 색상 설정 함수

## 3. Source Code

- [`opensw.c`](opensw%20project/opensw%20project/opensw.c): 달력 계산, 콘솔 인터페이스 및 메모 관리 기능 구현
- [`opensw project.sln`](opensw%20project/opensw%20project.sln): Visual Studio 솔루션 파일
- [`opensw project.vcxproj`](opensw%20project/opensw%20project/opensw%20project.vcxproj): Visual Studio 빌드 설정
- [`opensw project/`](opensw%20project/): 프로젝트 소스 코드 및 기존 빌드 결과물

## 4. Development Notes

- Windows 및 Visual Studio C/C++ 개발 환경 필요
- `windows.h`, `conio.h` 등 Windows 전용 헤더를 사용하므로 Linux 환경에서는 코드 수정 필요
- 메모는 실행 디렉터리의 `note.txt`에 구조체 형태로 저장하며, 메모 날짜에는 연도가 저장되지 않음
- 윤년 이후 평년 달력 초기화, 날짜 입력 검증, 파일 입출력 모드 및 메모 삭제 예외 처리는 추가 점검 필요
- 한글 입력을 위한 UTF-8 처리 코드는 현재 주석 처리되어 있음
- 개발 당시의 실습 소스코드로, 최신 환경에서 빌드 및 동작 검증 필요
