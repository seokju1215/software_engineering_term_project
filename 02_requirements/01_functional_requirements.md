# 2. Functional Requirements (기능 요구사항)

## 기능 요구사항 목록

| Number | Category | Requirement | Detail of Requirement |
|--------|----------|-------------|----------------------|
| FR-01 | General User Features | 차량 입차 등록 | 차량 번호판과 차종을 입력하여 입차 시각과 함께 등록한다. 상업용 차량은 입차를 거부한다. |
| FR-02 | General User Features | 주차 공간 배정 | 차량 유형에 따라 적합한 주차 공간을 자동으로 배정한다. 적합한 공간이 없을 경우 만차 안내를 출력한다. |
| FR-03 | General User Features | 차량 출차 처리 | 차량 번호판을 입력하여 출차를 처리하고 주차 공간을 반환한다. |
| FR-04 | General User Features | 주차 요금 계산 | 입차·출차 시각을 기반으로 요금을 계산한다. 무료 시간, 할인(경차·전기차), 최대 요금을 적용한다. |
| FR-05 | General User Features | 주차 요금 수납 | 현금 또는 카드로 요금을 수납하고 영수증 정보를 출력한다. |
| FR-06 | Administrator Features | 관리자 인증 | 관리자 ID와 비밀번호로 로그인한다. 인증 성공 시 관리자 화면으로 진입한다. |
| FR-07 | Administrator Features | 주차 현황 조회 | 전체 및 구역별(경차 전용·일반·전기차 전용) 주차 공간 사용 현황을 조회한다. |
| FR-08 | Administrator Features | 차량 정보 조회 | 차량 번호판으로 현재 주차 중인 차량의 유형, 입차 시각, 배정 공간을 조회한다. |
| FR-09 | Administrator Features | 주차 이력 조회 | 조회 기간을 지정하여 입출차 이력 및 요금 수납 이력을 조회한다. |
| FR-10 | Administrator Features | 주차 공간 관리 | 주차 공간의 구역 유형 및 활성/비활성 상태를 등록·수정한다. |

> **참고**: General User Features(FR-01~FR-05)는 로그인 없이 사용 가능하다.  
> Administrator Features(FR-06~FR-10)는 관리자 인증(FR-06) 후에만 접근 가능하다.

---

## 기능 상세

### FR-01. 차량 입차 등록

- **Number of requirement**: FR-01
- **Name of requirement**: 차량 입차 등록
- **Category of requirement**: General User Features
- **Definition**: 주차장에 진입하는 차량의 번호판과 차종을 등록하고 입차 시간을 기록한다.
- **Detailed Specification**:
  - 차량 번호판을 입력받아 시스템에 등록한다.
  - 차량 유형(경차, 일반차, 전기차, 상업용)을 선택한다.
  - 상업용 차량은 입차를 거부한다.
  - 입차 시각을 자동으로 기록한다.
  - 입차 성공 시 배정된 주차 공간 번호를 출력한다.

---

### FR-02. 주차 공간 배정

- **Number of requirement**: FR-02
- **Name of requirement**: 주차 공간 배정
- **Category of requirement**: General User Features
- **Definition**: 차량 유형에 따라 적합한 주차 공간을 자동으로 배정한다.
- **Detailed Specification**:
  - 경차: 경차 전용 구역 또는 일반 구역에 배정한다.
  - 일반차: 일반 구역에만 배정한다.
  - 전기차: 일반 구역 또는 전기차 전용 구역에 배정한다.
  - 상업용 차량: 배정 불가, 입차 거부 처리한다.
  - 해당 유형에 적합한 공간이 없을 경우 만차 안내를 출력한다.

---

### FR-03. 차량 출차 처리

- **Number of requirement**: FR-03
- **Name of requirement**: 차량 출차 처리
- **Category of requirement**: General User Features
- **Definition**: 차량 번호판을 기준으로 출차를 처리하고 주차 공간을 반환한다.
- **Detailed Specification**:
  - 차량 번호판을 입력받아 입차 기록을 조회한다.
  - 출차 시각을 자동으로 기록한다.
  - 주차 요금을 계산하여 출력한다.
  - 요금 수납 완료 후 해당 주차 공간을 빈 상태로 변경한다.
  - 미등록 차량 번호 입력 시 오류 메시지를 출력한다.

---

### FR-04. 주차 요금 계산

- **Number of requirement**: FR-04
- **Name of requirement**: 주차 요금 계산
- **Category of requirement**: General User Features
- **Definition**: 입차 시각과 출차 시각을 기반으로 주차 요금을 계산한다.
- **Detailed Specification**:
  - 무료 주차 시간(30분) 이내인 경우 요금을 부과하지 않는다.
  - 무료 시간 초과 후 단위 시간(10분)당 요금을 부과한다.
  - 경차는 기본 요금에서 50% 할인을 적용한다.
  - 전기차는 기본 요금에서 50% 할인을 적용한다.
  - 1일 최대 요금을 초과하지 않도록 상한을 적용한다.
  - 계산된 요금을 출차 처리 화면에 출력한다.

---

### FR-05. 주차 요금 수납

- **Number of requirement**: FR-05
- **Name of requirement**: 주차 요금 수납
- **Category of requirement**: General User Features
- **Definition**: 계산된 주차 요금을 수납 처리하고 수납 결과를 기록한다.
- **Detailed Specification**:
  - 현금 또는 카드 결제 방식을 선택할 수 있다.
  - 수납 금액이 요금과 일치하는지 확인한다.
  - 수납 완료 시 영수증 정보를 출력한다.
  - 수납 결과(시각, 금액, 결제 방식)를 이력에 저장한다.

---

### FR-06. 관리자 인증

- **Number of requirement**: FR-06
- **Name of requirement**: 관리자 인증
- **Category of requirement**: Administrator Features
- **Definition**: 시스템 관리 기능 접근을 위한 관리자 로그인 및 인증을 처리한다.
- **Detailed Specification**:
  - 관리자 ID와 비밀번호를 입력받아 인증한다.
  - 인증 실패 시 오류 메시지를 출력한다.
  - 인증 성공 시 관리자 메인 화면으로 이동한다.
  - 인증된 세션에서만 FR-07~FR-10의 관리 기능을 사용할 수 있다.

---

### FR-07. 주차 현황 조회

- **Number of requirement**: FR-07
- **Name of requirement**: 주차 현황 조회
- **Category of requirement**: Administrator Features
- **Definition**: 현재 주차 공간의 사용 현황을 구역별로 조회한다.
- **Detailed Specification**:
  - 전체 주차 공간 수와 사용 중인 공간 수를 표시한다.
  - 구역 유형(경차 전용, 일반, 전기차 전용)별 현황을 구분하여 표시한다.
  - 각 공간의 사용 여부와 차량 번호를 표시한다.
  - 관리자 인증(FR-06) 후에만 조회할 수 있다.

---

### FR-08. 차량 정보 조회

- **Number of requirement**: FR-08
- **Name of requirement**: 차량 정보 조회
- **Category of requirement**: Administrator Features
- **Definition**: 차량 번호판을 입력하여 현재 주차 중인 차량의 정보를 조회한다.
- **Detailed Specification**:
  - 차량 번호판을 입력받아 입차 기록을 검색한다.
  - 차량 유형, 입차 시각, 배정된 주차 공간 번호를 출력한다.
  - 현재 주차 중이 아닌 차량은 "미주차 차량" 안내를 출력한다.
  - 관리자 인증(FR-06) 후에만 조회할 수 있다.

---

### FR-09. 주차 이력 조회

- **Number of requirement**: FR-09
- **Name of requirement**: 주차 이력 조회
- **Category of requirement**: Administrator Features
- **Definition**: 특정 기간의 입출차 이력 및 요금 수납 이력을 조회한다.
- **Detailed Specification**:
  - 조회 기간(시작일, 종료일)을 입력받아 이력을 검색한다.
  - 차량 번호, 입차 시각, 출차 시각, 부과 요금을 목록으로 표시한다.
  - 관리자 인증(FR-06) 후에만 조회할 수 있다.

---

### FR-10. 주차 공간 관리

- **Number of requirement**: FR-10
- **Name of requirement**: 주차 공간 관리
- **Category of requirement**: Administrator Features
- **Definition**: 주차 공간의 구역 유형 및 사용 가능 여부를 관리한다.
- **Detailed Specification**:
  - 주차 공간 번호, 구역 유형(경차 전용/일반/전기차 전용)을 등록한다.
  - 공간별 사용 가능 여부(활성/비활성)를 설정한다.
  - 비활성 공간은 배정 대상에서 제외한다.
  - 관리자 인증(FR-06) 후에만 수정할 수 있다.
