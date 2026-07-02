## 개요

AIrony는 회원, 숙소, 예약·결제, 쿠폰, 찜, 상담 채팅을 중심으로 구성된 숙박 예약 서비스입니다. 아래 내용은 JPA 엔티티의 매핑을 기준으로 정리했습니다.

`User`, `Accommodation`, `Reservation`, `Coupon`, `ChatRoom`이 중심 엔티티이며, `UserCoupon`과 `AccommodationLike`가 다대다 관계를 풀어 주는 연결 엔티티 역할을 합니다.

## Mermaid ERD

```mermaid
erDiagram
    USERS ||--o{ RESERVATIONS : makes
    ACCOMMODATIONS ||--o{ RESERVATIONS : booked_for
    USERS ||--o{ USER_COUPONS : owns
    COUPONS ||--o{ USER_COUPONS : issued_as
    USER_COUPONS o|--o{ RESERVATIONS : applied_to
    RESERVATIONS ||--|| PAYMENTS : paid_by
    PAYMENTS ||--o{ REFUNDS : refunded_as
    USERS ||--o{ ACCOMMODATION_LIKES : creates
    ACCOMMODATIONS ||--o{ ACCOMMODATION_LIKES : receives
    USERS ||--o{ CHAT_ROOMS : member
    USERS o|--o{ CHAT_ROOMS : admin
    ACCOMMODATIONS o|--o{ CHAT_ROOMS : subject
    CHAT_ROOMS ||--o{ CHAT_MESSAGES : contains
    USERS ||--o{ CHAT_MESSAGES : sends

    USERS {
        BIGINT id PK
        VARCHAR email UK
        VARCHAR password
        VARCHAR name
        VARCHAR phone_number
        VARCHAR role
        DATETIME created_at
        DATETIME updated_at
    }

    ACCOMMODATIONS {
        BIGINT id PK
        VARCHAR region
        VARCHAR name
        VARCHAR address
        VARCHAR description
        INT price
        VARCHAR status
        DATETIME created_at
        DATETIME updated_at
    }

    RESERVATIONS {
        BIGINT id PK
        VARCHAR reservation_number UK
        BIGINT user_id FK
        BIGINT accommodation_id FK
        BIGINT user_coupon_id FK
        DATE check_in_date
        DATE check_out_date
        INT original_price
        INT discount_amount
        INT final_price
        VARCHAR status
        DATETIME created_at
        DATETIME updated_at
    }

    PAYMENTS {
        BIGINT id PK
        BIGINT reservation_id FK,UK
        VARCHAR payment_number UK
        INT amount
        VARCHAR status
        DATETIME paid_at
        DATETIME created_at
        DATETIME updated_at
    }

    REFUNDS {
        BIGINT id PK
        BIGINT payment_id FK
        INT refund_amount
        VARCHAR reason
        VARCHAR status
        DATETIME refunded_at
    }

    COUPONS {
        BIGINT id PK
        VARCHAR name
        INT discount_amount
        INT total_quantity
        INT remaining_quantity
        DATETIME started_at
        DATETIME ended_at
        VARCHAR status
    }

    USER_COUPONS {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT coupon_id FK
        DATETIME issued_at
        DATETIME used_at
        DATETIME expired_at
    }

    ACCOMMODATION_LIKES {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT accommodation_id FK
        DATETIME created_at
        DATETIME updated_at
    }

    CHAT_ROOMS {
        BIGINT id PK
        BIGINT member_id FK
        BIGINT admin_id FK
        BIGINT accommodation_id FK
        VARCHAR title
        VARCHAR status
        DATETIME created_at
        DATETIME updated_at
    }

    CHAT_MESSAGES {
        BIGINT id PK
        BIGINT chat_room_id FK
        BIGINT sender_id FK
        VARCHAR content
        VARCHAR message_type
        DATETIME read_at
        DATETIME created_at
    }
```

## 주요 관계와 설계 의도

### 회원과 예약

- 한 회원은 여러 예약을 만들 수 있습니다: `User 1 : N Reservation`.
- 한 숙소에는 기간이 서로 다른 여러 예약이 존재할 수 있습니다: `Accommodation 1 : N Reservation`.
- 예약은 생성 시점의 정상가, 할인액, 최종 결제액을 각각 저장합니다.
- 숙소 가격이나 쿠폰 정보가 나중에 변경되더라도 예약 당시 금액을 보존할 수 있습니다.
- 예약 상태는 `PENDING_PAYMENT`, `CONFIRMED`, `CANCELED`로 관리합니다.

### 예약과 결제·환불

- `Payment.reservation_id`에는 유니크 제약이 있으므로 예약 하나당 결제 하나만 저장됩니다.
- 현재 결제는 외부 PG 연동 없이 즉시 `PAID` 상태로 생성되는 가상 결제입니다.
- 예약 취소 시 결제는 `REFUNDED`, 예약은 `CANCELED`로 변경됩니다.
- 예약 취소가 완료되면 별도의 `Refund` 이력이 생성됩니다.
- `Payment 1 : N Refund`로 매핑되어 있지만 현재 서비스 흐름에서는 한 번의 전체 환불만 생성합니다.

### 쿠폰

- `Coupon`은 발급 가능한 쿠폰의 원본 정보와 전체·잔여 수량을 관리합니다.
- `UserCoupon`은 특정 회원에게 실제로 발급된 쿠폰입니다.
- `(user_id, coupon_id)` 유니크 제약으로 같은 회원의 동일 쿠폰 중복 발급을 최종 차단합니다.
- 예약에서 쿠폰은 선택 사항이므로 `user_coupon_id`는 `null`일 수 있습니다.
- 쿠폰 사용 시 `used_at`을 기록하고, 예약 취소 시 다시 `null`로 복구합니다.

### 숙소 찜

- `AccommodationLike`는 회원과 숙소의 다대다 관계를 연결합니다.
- 한 회원은 여러 숙소를 찜할 수 있고, 하나의 숙소도 여러 회원에게 찜을 받을 수 있습니다.
- `(user_id, accommodation_id)` 유니크 제약으로 같은 숙소를 중복 찜할 수 없습니다.
- 찜 데이터는 DB에 저장되는 원본 데이터입니다.
- Redis Sorted Set의 인기 숙소 점수는 조회 성능을 높이기 위한 파생 데이터입니다.

### 채팅

- 회원이 상담방을 만들면 `member_id`가 설정되고 `admin_id`는 비어 있습니다.
- 관리자가 상담을 수락하면 `admin_id`가 설정되고 상태가 `WAITING`에서 `IN_PROGRESS`로 변경됩니다.
- 상담이 끝나면 상태가 `COMPLETED`로 변경됩니다.
- 숙소와 무관한 일반 문의도 가능하므로 `accommodation_id`는 선택 값입니다.
- 메시지는 채팅방과 발신자를 참조합니다.
- `(chat_room_id, id)` 인덱스가 채팅방별 커서 기반 메시지 조회를 지원합니다.

## 주요 상태값

### 회원 역할

| 값 | 설명 |
|---|---|
| `MEMBER` | 일반 회원 |
| `ADMIN` | 관리자 |

### 숙소 상태

| 값 | 설명 |
|---|---|
| `ACTIVE` | 예약 가능한 숙소 |
| `INACTIVE` | 예약할 수 없는 숙소 |

### 예약 상태

| 값 | 설명 |
|---|---|
| `PENDING_PAYMENT` | 결제 대기 |
| `CONFIRMED` | 결제 및 예약 확정 |
| `CANCELED` | 예약 취소 |

### 결제 상태

| 값 | 설명 |
|---|---|
| `PAID` | 결제 완료 |
| `REFUNDED` | 환불 완료 |

### 쿠폰 상태

| 값 | 설명 |
|---|---|
| `ACTIVE` | 발급 가능 |
| `INACTIVE` | 발급 불가 |

### 채팅방 상태

| 값 | 설명 |
|---|---|
| `WAITING` | 관리자 배정 대기 |
| `IN_PROGRESS` | 상담 진행 중 |
| `COMPLETED` | 상담 완료 |

### 채팅 메시지 유형

| 값 | 설명 |
|---|---|
| `TEXT` | 일반 텍스트 메시지 |
| `SYSTEM` | 시스템 메시지 |

## 주요 제약조건

| 테이블 | 제약조건 | 목적 |
|---|---|---|
| `users` | `email` UNIQUE | 이메일 중복 가입 방지 |
| `reservations` | `reservation_number` UNIQUE | 예약번호 중복 방지 |
| `payments` | `reservation_id` UNIQUE | 예약당 결제 한 건 보장 |
| `payments` | `payment_number` UNIQUE | 결제번호 중복 방지 |
| `user_coupons` | `(user_id, coupon_id)` UNIQUE | 동일 쿠폰 중복 발급 방지 |
| `accommodation_likes` | `(user_id, accommodation_id)` UNIQUE | 중복 찜 방지 |
| `chat_messages` | `(chat_room_id, id)` INDEX | 채팅방별 커서 조회 최적화 |

## 주요 테이블 역할

| 테이블 | 역할 |
|---|---|
| `users` | 회원 정보와 권한 관리 |
| `accommodations` | 숙소 기본 정보와 예약 가능 상태 관리 |
| `reservations` | 예약 기간, 금액, 상태 관리 |
| `payments` | 예약별 결제 정보 관리 |
| `refunds` | 결제 환불 이력 관리 |
| `coupons` | 쿠폰 원본 정보와 잔여 수량 관리 |
| `user_coupons` | 회원에게 발급된 쿠폰과 사용 상태 관리 |
| `accommodation_likes` | 회원의 숙소 찜 관계 관리 |
| `chat_rooms` | 회원과 관리자 사이의 상담방 관리 |
| `chat_messages` | 상담방 메시지 이력 관리 |

## 확인이 필요한 부분

- TODO: 운영 DB에 `accommodations(region, status, price)` 복합 인덱스가 마이그레이션으로 적용되는지 확인해야 합니다. 엔티티에는 해당 인덱스 선언이 없습니다.
- TODO: 일부 `@JoinColumn`에 `nullable = false`가 명시되지 않았습니다. 실제 DB 스키마의 NULL 허용 여부를 확인해야 합니다.
- TODO: 환불을 결제당 한 건만 허용하려면 `refunds.payment_id` 유니크 제약 또는 별도의 부분 환불 정책이 필요합니다.