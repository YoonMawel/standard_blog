# Blog Project Plan

## 목표
Django REST API와 React 프론트엔드를 직접 구현한 포트폴리오용 블로그 서비스를 만든다.

백엔드 중심으로 API 설계, 인증, DB 모델링을 보여주고,
프론트엔드는 React로 직접 구현하여 전체 서비스 흐름을 완성한다.

## 기술 스택

### Backend
- Python
- Django
- Django REST Framework
- PostgreSQL
- Simple JWT
- drf-spectacular / Swagger

### Frontend
- React
- TypeScript
- Vite
- Tailwind CSS
- TanStack Query
- React Hook Form
- Zod

### Infra
- Docker Compose
- GitHub Actions
- Backend 배포: Render 또는 Railway
- Frontend 배포: Vercel 또는 Netlify

## MVP 기능
- 홈에서 최신 글 목록을 볼 수 있다.
- 글 목록을 페이지네이션으로 조회할 수 있다.
- 글 상세를 조회할 수 있다.
- 관리자는 로그인할 수 있다.
- 관리자는 글을 작성할 수 있다.
- 관리자는 글을 수정할 수 있다.
- 관리자는 글을 삭제할 수 있다.
- 글에 태그를 등록할 수 있다.
- 제목/내용으로 글을 검색할 수 있다.
- 방문자는 댓글을 작성할 수 있다.

## 추가 기능
- 이미지 업로드
- 공개/비공개 글
- 임시저장
- 관리자 대시보드
- 테스트 코드
- Swagger API 문서
- Docker 개발 환경
- 배포

## 화면
- / : 홈 + 최신 글 목록
- /posts : 글 목록
- /posts/:id : 글 상세
- /login : 관리자 로그인
- /admin/posts/new : 글 작성
- /admin/posts/:id/edit : 글 수정

## 데이터
- users
- posts
- tags
- post_tags
- comments

## API
- POST /api/auth/login
- POST /api/auth/refresh
- GET /api/posts
- GET /api/posts/:id
- POST /api/posts
- PATCH /api/posts/:id
- DELETE /api/posts/:id
- GET /api/tags
- POST /api/posts/:id/comments
- DELETE /api/comments/:id

## 오늘 할 일
- PLAN.md 수정
- README.md 초안 작성
- backend / frontend / docs 폴더 생성
- Django 프로젝트 생성
- React 프로젝트 생성