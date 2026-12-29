Convenience Store POS Database

Oracle 기반 편의점 POS 데이터베이스 프로젝트입니다.
상품 판매 및 결제, 환불, 재고 관리 등의 데이터 처리 구조를 설계하고 PL/SQL을 활용하여 주요 기능을 구현했습니다.

1. Project Overview

프로젝트명: 편의점 POS 데이터베이스

프로젝트 유형: 팀 프로젝트

개발 기간: [2026.06.24 ~ 2026.07.05 / 5인 참여]

DBMS: Oracle 21c XE

Language: SQL, PL/SQL

Tool: Oracle SQL Developer, ERD Tool

2. Database Design

편의점 POS 운영을 위한 데이터베이스 구조 설계

판매, 결제, 상품, 재고 등 주요 데이터 관리

테이블 간 PK 및 FK 관계 구성

ERD를 통한 데이터 구조 시각화

3. My Implementation

3-1. 환불 처리 프로시저 (UP_REFUND)

판매 건의 기존 환불 여부 확인 및 중복 환불 방지

결제 및 결제 상세 환불 데이터 등록

판매 상세 내역에 환불 기록 추가

환불 상품 수량만큼 재고 복구

재고 상세 테이블에 환불 입고 이력 등록

COMMIT 및 ROLLBACK을 통한 트랜잭션 처리

3-2. 영수증 출력 프로시저 (UP_RECEIPT)

판매 상태에 따른 구매·환불 영수증 구분

상품별 수량 및 금액 출력

결제 수단별 결제 내역 출력

할인 금액, 사용 포인트 및 최종 결제 금액 출력

DBMS_OUTPUT을 활용한 영수증 형식 구현

3-3. PK 생성 함수

UF_NEXT_PAYMENT

UF_NEXT_PAYMENT_DETAIL

UF_NEXT_SALE_DETAIL

UF_NEXT_STOCK_DETAIL

각 테이블의 기존 PK 값을 조회하여 다음 식별자를 생성하는 함수 구현

4. Repository Structure

ConvenienceStore-POS-DB/
├── 01_Database/
│ ├── ERD.exerd
│ ├── ERD.png
│ └── CREATE_TABLE.sql
├── 02_My_Implementation/
│ ├── UP_REFUND.sql
│ ├── UP_RECEIPT.sql
│ └── PK_FUNCTIONS.sql
├── 03_Test_Result/
│ ├── purchase_receipt.png
│ ├── refund_receipt.png
│ ├── stock_before_refund.png
│ └── stock_after_refund.png
└── 04_Document/
└── Project_Summary.pdf

5. Test Results

구매 영수증 출력 결과 확인

환불 영수증 출력 결과 확인

환불 전후 재고 수량 비교

환불 처리에 따른 재고 복구 및 이력 등록 확인

6. Project Document

상세한 프로젝트 설명, 데이터베이스 설계 및 구현 내용은 아래 문서를 참고해 주세요.

04_Document/Project_Summary.pdf

Note: 본 저장소는 팀 프로젝트 결과물 중 개인 담당 구현 내용을 중심으로 정리한 포트폴리오용 저장소입니다.
