# 진행할 작업(BACKLOG)

## 1. 프론트엔드 (Frontend)
- [x] 프로젝트 구조 설정 및 의존성 설치 (Vite + React + TS)
- [x] 채팅 UI 및 결과 카드 컴포넌트 뼈대 구조화 (App.tsx, TrainCard.tsx)
- [x] 입력 상태 및 로딩, 에러 핸들링 고도화
- [x] 반응형 및 UI 최적화 완료

## 2. 백엔드 (Backend)
- [x] 서버 뼈대 및 기본 API (`/api/chat`, `/api/reservation`) 설정
- [x] Gemini 연동 및 자연어 처리 프롬프트 작성 (환각 방지 포함)
- [x] DB 연동 (SQLite 마이그레이션) 및 데이터 조회 로직 (train_route_json 구간 검색) 생성
- [x] 자동 좌석 배정 알고리즘 및 가계약 결재 더미 로직 구현 완료

## 3. 데이터베이스 (Database)
- [x] `train_info` 및 `reservation` 테이블 스키마 작성
- [x] 제공될 CSV 데이터를 파싱하여 DB에 INSERT 하는 초기화(`seed.ts`) 스크립트 작성 및 적용 완료
