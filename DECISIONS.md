# 확정된 결정사항 (DECISIONS)

## 프로젝트 관리 정책
- 6단계 개발 프로세스 준수 (목표정의 -> 요구사항화 -> 개념·구조설계 -> 작업분해 -> 구현 -> 검증·운영)
- 단계 사이에 사용자의 지시 전까지 다음 스텝으로 넘어가지 않음
- 보조 문서(DECISIONS, ASSUMPTIONS, OPEN_QUESTIONS, context)를 통해 프로젝트 진행 상황 지속 기록

## 시스템 기본 정의
- **시스템 명**: RailGPT (가칭)
- **개요**: 자연어 기반 KTX/SRT 통합 열차 조회 및 자동 좌석 배정 안내 MVP 시스템

## 아키텍처 및 기술 스택 (STEP 3)
- **Frontend**: React + TypeScript (채팅 형식의 UI 및 결과 카드 컴포넌트)
- **Backend**: Express.js + Node.js (REST API, `/api/chat` 엔드포인트 제공)
- **Database**: MySQL (계정 및 열차 정보 저장, `train_info`, `reservation` 테이블)
- **통신 방식**: Client(React) -> Server(Express) JSON 형태의 HTTP POST 요청

## MVP 범위 (In/Out Scope)
### In Scope (구현 대상)
- 사용자의 자연어 입력 텍스트 분석 (출발/도착역, 시간, 인원, 좌석 선호 추출)
- 정적 열차 데이터(CSV) 기반 DB 구축 및 검색 (`train_route_json` 활용)
- KTX/SRT 통합 검색 및 결과 화면(카드 형태) 안내
- 선택된 열차에 대한 가계약 결재 및 자동 좌석 번호 배정

### Out of Scope (제외 대상)
- 실제 외부 결제 연동 및 KTX/SRT 예약 확정 시스템 연동
- 회원가입/로그인 및 내 정보 제공
- 시각적인 UI 맵 좌석 직접 선택 기능
- 관리자(백오피스) 페이지
- 실시간 API 기반 잔여좌석 동기화, 음성 인식
