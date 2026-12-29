<div align="center">

# 🧾 Convenience Store POS Database

### Oracle 기반 편의점 POS 데이터베이스 프로젝트

판매 · 결제 · 환불 · 재고 데이터 처리와 PL/SQL 기능 구현

<br/>

![Oracle](https://img.shields.io/badge/Oracle_21c-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)
![PLSQL](https://img.shields.io/badge/PL%2FSQL-CC2927?style=for-the-badge)
![Project](https://img.shields.io/badge/Team_Project-5C6BC0?style=for-the-badge)

</div>

---

## 📌 Project Overview

편의점 POS 운영을 위한 데이터베이스 팀 프로젝트입니다.  
상품 판매 및 결제, 환불, 재고 관리에 필요한 데이터 구조를 설계하고, 개인 담당 영역에서는 PL/SQL을 활용해 환불 처리와 영수증 출력 기능을 구현했습니다.

| 항목 | 내용 |
| --- | --- |
| **Project** | 편의점 POS 데이터베이스 |
| **기간** | 2026.06.24 – 2026.07.05 |
| **인원** | 5명 |
| **DBMS** | Oracle 21c XE |
| **Language** | SQL, PL/SQL |
| **Tools** | Oracle SQL Developer, ERD Tool |

## 🧰 Tech Stack

![Oracle](https://img.shields.io/badge/Oracle_21c-F80000?style=flat-square&logo=oracle&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)
![PLSQL](https://img.shields.io/badge/PL%2FSQL-CC2927?style=flat-square)

## 🗂️ Database Design

판매, 결제, 상품, 재고 등 POS 운영에 필요한 주요 데이터를 관계형 데이터베이스로 구성했습니다.

**ERD**

![Database ERD](01_Database/ERD.png)

- 테이블 간 PK / FK 관계 구성
- 판매 및 결제 데이터와 재고 데이터 관리
- 테이블 생성 DDL 및 ERD 원본 포함

## 💻 My Implementation

### 1. 환불 처리 프로시저 · `UP_REFUND`

- 판매 건의 기존 환불 여부를 확인하여 중복 환불 방지
- 결제 및 결제 상세 환불 데이터 등록
- 판매 상세 내역에 환불 기록 추가
- 환불 상품 수량만큼 재고 복구
- 재고 상세 테이블에 환불 입고 이력 등록
- COMMIT / ROLLBACK을 통한 트랜잭션 처리

📄 [UP_REFUND.sql](02_My_Implementation/UP_REFUND.sql)

### 2. 영수증 출력 프로시저 · `UP_RECEIPT`

- 판매 상태에 따라 구매·환불 영수증 구분
- 상품별 수량 및 금액 출력
- 결제 수단별 결제 내역 출력
- 할인 금액, 사용 포인트 및 최종 결제 금액 출력
- DBMS_OUTPUT을 활용한 영수증 형식 구현

📄 [UP_RECEIPT.sql](02_My_Implementation/UP_RECEIPT.sql)

### 3. PK 생성 함수

다음 식별자를 생성하는 함수 4종을 구현했습니다.

- `UF_NEXT_PAYMENT`
- `UF_NEXT_PAYMENT_DETAIL`
- `UF_NEXT_SALE_DETAIL`
- `UF_NEXT_STOCK_DETAIL`

📄 [PK_FUNCTIONS.sql](02_My_Implementation/PK_FUNCTIONS.sql)

> 참고: 함수는 각 테이블의 MAX 값을 조회해 다음 식별자를 생성하는 방식입니다. 같은 SQL 파일에는 별도의 시퀀스 정의도 포함되어 있습니다.

## 🧪 Test Results

### 구매 · 환불 영수증 비교

<table>
  <tr>
    <th align="center">🛒 구매 영수증</th>
    <th align="center">↩️ 환불 영수증</th>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="03_Test_Result/purchase_receipt.png" alt="Purchase Receipt" width="100%" />
    </td>
    <td align="center" width="50%">
      <img src="03_Test_Result/refund_receipt.png" alt="Refund Receipt" width="100%" />
    </td>
  </tr>
</table>

### 환불 전후 재고 비교

<table>
  <tr>
    <th align="center">📦 환불 전</th>
    <th align="center">📥 환불 후</th>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="03_Test_Result/stock_before_refund.png" alt="Stock Before Refund" width="100%" />
    </td>
    <td align="center" width="50%">
      <img src="03_Test_Result/stock_after_refund.png" alt="Stock After Refund" width="100%" />
    </td>
  </tr>
</table>

**검증 항목**
- 구매 영수증 출력 결과 확인
- 환불 영수증 출력 결과 확인
- 환불 전후 재고 수량 비교
- 환불 처리에 따른 재고 복구 및 이력 등록 확인

## 📁 Repository Structure

```text
ConvenienceStore-POS-DB/
├── 01_Database/
│   ├── CREATE_TABLE.sql
│   ├── ERD.exerd
│   └── ERD.png
├── 02_My_Implementation/
│   ├── UP_REFUND.sql
│   ├── UP_RECEIPT.sql
│   └── PK_FUNCTIONS.sql
├── 03_Test_Result/
│   ├── purchase_receipt.png
│   ├── refund_receipt.png
│   ├── stock_before_refund.png
│   └── stock_after_refund.png
└── 04_Document/
    └── project_Summry.pdf
```

## 📄 Project Document

프로젝트의 상세 설명과 구현 내용은 아래 PDF에서 확인할 수 있습니다.

📘 [프로젝트 요약 및 포트폴리오 PDF](04_Document/project_Summry.pdf)

---

<div align="center">
  <sub>Team Project · Personal implementation focused repository</sub>
</div>
