프로포절
1. Necessity of the Term Project (필요성)
주차장은 차량의 입차와 출차가 반복적으로 발생하는 입·출력 중심 시스템이다.
하지만 수기로 관리하거나 단순한 시스템을 사용할 경우 다음과 같은 문제가 발생한다.
•	차량 입·출차 기록 누락
•	주차 공간 현황 파악 어려움
•	요금 계산 오류
•	관리자의 비효율적인 운영
따라서, 차량의 입차/출차 및 주차 상태를 체계적으로 관리할 수 있는 정보 시스템이 필요하다.
 
2. Goal of the Term Project (목표)
•	차량 입차/출차를 정확하게 관리
•	주차 공간 상태를 실시간으로 관리
•	주차 요금을 자동으로 계산
•	관리자 중심의 효율적인 관리 시스템 설계
 
3. Problem Description (문제 정의)
차량 유형과 주차 공간 간의 관계를 명확한 규칙으로 정의하고 이를 시스템으로 구현하는 것을 목표로 한다.
이를 위해 다음과 같은 제약 조건(Constraints)과 운영 규칙(Operation Rules)을 설정한다:
🚗 차량 유형
•	경차
•	일반차
•	전기차
•	상업용 차량 (주차 불가)
🅿️ 주차 공간 유형
•	경차 전용 자리
•	일반 차량 자리
•	전기차 전용 자리
주차 규칙 (Constraints)
•	경차 → 경차 자리, 일반 자리 이용 가능
•	일반차 → 일반 자리만 이용 가능
•	전기차 → 일반 자리, 전기차 자리 이용 가능 → 경차일 경우만 경차자리 이용 가능
•	상업용 차량 → 모든 주차 공간 이용 불가
⏱️ 운영 규칙 (Time & Pricing Rules)
본 시스템은 주차 관리의 완성도를 위해 다음과 같은 시간 및 요금 규칙을 포함한다:
•	입차 시각과 출차 시각을 기록 (Timestamp 기반 관리)
•	주차 시간에 따른 요금 자동 계산
•	일정 시간 무료 또는 기본 요금 적용 (예: 30분 무료)
•	시간 단위 또는 구간별 요금 부과 (예: 10분당 요금)
💰 할인 및 요금 정책
•	경차: 요금 할인 적용 (예: 50%)
•	전기차: 요금 할인 또는 일부 면제
•	특정 조건(예: 종일권): 고정 요금 적용
🕒 최대 요금 제한
•	일정 시간(예: 24시간) 이후 요금 증가 중단 → 최대 요금(cap) 적용
 
4. Main Functions (주요 기능)
1.	차량 입차 등록
2.	차량 출차 처리
3.	주차 공간 상태 관리
4.	주차 요금 계산
5.	차량 조회
6.	관리자 관리 기능
 
5. Work Breakdown Structure (WBS)
1.	Project Initiation & Planning (Proposal 단계)
1.1 Problem Definition 1.2 Topic 선정 및 필요성 분석 1.3 Project Goal 정의 1.4 High-level Scenario 작성 1.5 주요 기능 정의 (Main Functions) 1.6 Work Breakdown Structure 작성 1.7 Project Schedule 수립 1.8 Team Role 분담
2.	Requirement Analysis
2.1 Detailed Problem Description 2.2 Functional Requirements Specification 2.3 Non-functional Requirements Specification 2.4 Domain Specification 2.5 Scenario 구체화 (Use-case 기반) 2.6 UML for Requirement Analysis   - Use Case Diagram   - Activity Diagram (optional)
3.	System Design
3.1 System Architecture 설계 3.2 ERD 설계 3.3 Class Diagram 설계 3.4 Interface Design 3.5 Detailed Function Design
4.	Detailed Design
4.1 Sequence Diagram 4.2 Data Flow 및 로직 구체화 4.3 주요 기능 상세 설계
5. Documentation & Finalization (Final Report + 발표)
5.1 Requirement Specification 정리 5.2 Design Specification 정리 5.3 SDS (Software Design Specification) 작성 5.4 Final Report 작성 5.5 Presentation 자료 제작 (PPT) 5.6 최종 제출 및 발표 준비
 
6. Schedule (일정)
Week	Task
Week 1	문제 정의 및 시나리오 작성
Week 2	기능 목록 및 상세 정의
Week 3	Use Case Diagram
Week 4	ERD 설계
Week 5	Class Diagram
Week 6	Sequence Diagram
Week 7	Interface / Detailed Design
Week 8	SDS 정리 및 제출
 
7. Roles (팀원 역할)
•	요구사항 분석 담당 
•	UML 설계 담당
•	SDS 설계 담당
