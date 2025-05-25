## 프로젝트 소개
- 프로젝트 이름 : TodoWithGit
- 오픈소스 : TodoMVC
- 목적 및 목표
  1. 오픈소스 기능 분석과 기능 확장
  2. GitHub 협업 구조 확립 (브랜치, PR, 이슈 등)
  3. 프로젝트에 필요한 오픈소스(TodoMVC) 사용 및 이해
- 사용 기술 : Django, GitPython, JavaScript, Webpack, HTML/CSS

## 역할 분담
김기룡 : 백엔드 구현, API 설계, GitPython 연동
- 필수 기능 API 설계, GitPython 라이브러리 사용하여 Git 계정 연동(커밋, 브랜치 선택, 푸시 등 기능 구현)
강동원 : 프론트엔드 기능 구현, UI 구성
- TodoMVC오픈소스 사용, 프론트엔드 기능추가 및 백엔드 연결

## 설치 및 실행 방법
1. 백엔드
cd backend
`python -m venv .venv`
`.venv\Scripts\activate`
`python manage.py runserver`
2. 프론트엔드
`cd frontend`
`npm install`
`npm start`

## 폴더 및 파일 구조 설명
TodoGit/ : 프로젝트 폴더
backend/ : 벡엔드 폴더
todoapp/ : Django기반의 앱
views.py : 핵심 API 로직으로 구현된 파일
urls.py : views.py의 함수들과 URL 경로를 연결하는 파일
manage.py : Django 서버를 관리하는 명령어를 실행할 수 있는 CLI 도구
frontend/ : 프론트엔드 폴더
todo.controller.js : 기능들을 처리하는 컴트롤러 js 파일
webpack/ : 웹팩 설정 폴더
webpack.dev.js : 개발용 빌드 설정

## API 목록
- GET | /api/branches/ | 로컬 브랜치 목록 조회
- GET | /api/all-branches-files/ | 모든 브랜치의 파일 목록 조회
- GET | /api/files/all/?branch=브랜치명 | 특정 브랜치의 전체 파일 목록
- GET | /api/changed-files/?branch=브랜치명 | 특정 브랜치의 변경된 파일 목록
- POST | /api/commit/ | 변경 사항 커밋
- POST | /api/setup-user/ | Git 사용자 정보 설정
- POST | /api/branches/create/ | 브랜치 생성
- POST | /api/branches/delete/ | 브랜치 삭제
- POST | /api/set-remote/ | 원격 저장소 URL 설정
- POST | /api/push/ | 원격 저장소로 push




