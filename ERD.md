# API 명세

## 공통 사항

### Base URL

```text
http://localhost:8080
```

### 인증

로그인 성공 시 발급되는 JWT Access Token을 사용합니다.

```http
Authorization: Bearer {accessToken}
```

Spring Security 설정상 다음 요청은 인증 없이 접근할 수 있습니다.

- `POST /api/auth/signup`
- `POST /api/auth/login`
- `/api/accommodations/**`
- `GET /api/coupons`
- `/ws/**`

`/api/admin/**`는 `ADMIN` 역할이 필요하고, 나머지 API는 인증이 필요합니다. WebSocket 연결 경로는 HTTP 보안 설정에서 허용하지만 실제 STOMP 메시지는 `WebSocketAuthInterceptor`가 인증·권한을 검사합니다.

### 공통 응답 형식

성공 응답:

```json
{
  "status": 200,
  "message": "요청 성공",
  "data": {}
}
```

실패 응답:

```json
{
  "status": 400,
  "code": "ERROR_CODE",
  "message": "오류 메시지"
}
```

`data` 또는 `code`가 `null`이면 JSON 응답에서 제외됩니다.

## 전체 API 요약

| 도메인 | Method | URL | 설명 | 인증 |
|---|---|---|---|---|
| 인증 | POST | `/api/auth/signup` | 회원가입 | 불필요 |
| 인증 | POST | `/api/auth/login` | 로그인 | 불필요 |
| 회원 | GET | `/api/users/me` | 내 정보 조회 | 필요 |
| 숙소 | GET | `/api/accommodations` | 숙소 목록 조회 | 불필요 |
| 숙소 | GET | `/api/accommodations/{accommodationId}` | 숙소 상세 조회 | 불필요 |
| 숙소 | GET | `/api/accommodations/search` | 조건별 숙소 검색 | 불필요 |
| 숙소 | GET | `/api/accommodations/popular-accommodations` | 인기 숙소 조회 | 불필요 |
| 찜 | POST | `/api/accommodationLikes/{accommodationId}` | 숙소 찜 등록 | 필요 |
| 찜 | DELETE | `/api/accommodationLikes/{accommodationId}` | 숙소 찜 취소 | 필요 |
| 찜 | GET | `/api/accommodationLikes/me` | 내 찜 목록 조회 | 필요 |
| 쿠폰 | GET | `/api/coupons` | 쿠폰 목록 조회 | 불필요 |
| 쿠폰 | POST | `/api/coupons/{couponId}/issue` | 쿠폰 발급 | 필요 |
| 쿠폰 | GET | `/api/coupon/me` | 내 쿠폰 목록 조회 | 필요 |
| 예약 | POST | `/api/reservations` | 예약 및 가상 결제 생성 | 필요 |
| 예약 | GET | `/api/reservations/me` | 내 예약 목록 조회 | 필요 |
| 예약 | GET | `/api/reservations/{reservationId}` | 내 예약 상세 조회 | 필요 |
| 예약 | PATCH | `/api/reservations/{reservationId}/cancel` | 예약 취소 및 환불 | 필요 |
| 채팅 | POST | `/api/chat-rooms` | 상담방 생성 | 필요 |
| 채팅 | GET | `/api/chat-rooms/me` | 내 상담방 목록 조회 | 필요 |
| 채팅 | GET | `/api/chat-rooms/{chatRoomId}` | 상담방 상세 조회 | 필요 |
| 채팅 | GET | `/api/chat-rooms/{chatRoomId}/messages` | 메시지 이력 조회 | 필요 |
| 관리자 채팅 | GET | `/api/admin/chat-rooms` | 상담방 목록 조회 | ADMIN |
| 관리자 채팅 | PATCH | `/api/admin/chat-rooms/{chatRoomId}/accept` | 상담 수락 | ADMIN |
| 관리자 채팅 | PATCH | `/api/admin/chat-rooms/{chatRoomId}/complete` | 상담 완료 | ADMIN |
| WebSocket | STOMP SEND | `/pub/chat-rooms/{chatRoomId}/messages` | 메시지 전송 | 필요 |

<details>
<summary><strong>인증 API</strong></summary>

## 인증 API

### 회원가입

`POST /api/auth/signup`

Request Body:

| 필드 | 타입 | 필수 | 제약조건 |
|---|---|---:|---|
| `email` | String | O | 이메일 형식 |
| `password` | String | O | 8~15자, 영문·숫자·특수문자 포함 |
| `name` | String | O | 공백 불가 |
| `phoneNumber` | String | O | `01x-xxx(x)-xxxx` 형식 |

```json
{
  "email": "member@example.com",
  "password": "Password1!",
  "name": "홍길동",
  "phoneNumber": "010-1234-5678"
}
```

Response `201 Created` data:

```json
{
  "id": 1,
  "email": "member@example.com",
  "name": "홍길동",
  "role": "MEMBER"
}
```

### 로그인

`POST /api/auth/login`

Request Body: `email`, `password`

Response `200 OK` data:

```json
{
  "accessToken": "jwt-token"
}
```

</details>

<details>
<summary><strong>회원 API</strong></summary>

## 회원 API

### 내 정보 조회

`GET /api/users/me`

Response `200 OK` data:

```json
{
  "id": 1,
  "email": "member@example.com",
  "name": "홍길동",
  "phoneNumber": "010-1234-5678",
  "role": "MEMBER"
}
```

</details>

<details>
<summary><strong>숙소 API</strong></summary>

## 숙소 API

### 숙소 목록 조회

`GET /api/accommodations`

Response data:

```json
[
  {
    "id": 1,
    "name": "숙소명",
    "price": 100000
  }
]
```

### 숙소 상세 조회

`GET /api/accommodations/{accommodationId}`

Response data 필드:

- `name`
- `address`
- `description`
- `price`
- `status`

### 숙소 검색

`GET /api/accommodations/search`

| Query Parameter | 타입 | 필수 | 설명 |
|---|---|---:|---|
| `region` | String | X | 지역 일치 |
| `minPrice` | Integer | X | 최소 가격 이상 |
| `maxPrice` | Integer | X | 최대 가격 이하 |
| `name` | String | X | 숙소명 부분 검색 |
| `status` | Enum | X | `ACTIVE`, `INACTIVE` |

응답에는 `id`, `region`, `price`, `name`, `status`가 포함됩니다. 결과는 가격 오름차순입니다.

### 인기 숙소 조회

`GET /api/accommodations/popular-accommodations`

| Query Parameter | 타입 | 기본값 | 허용값 |
|---|---|---|---|
| `rankingType` | Enum | `ALL` | `ALL`, `DAILY`, `WEEKLY`, `MONTHLY` |

Response data:

```json
[
  {
    "accommodationId": 1,
    "accommodationName": "숙소명",
    "likeCount": 10
  }
]
```

</details>

<details>
<summary><strong>숙소 찜 API</strong></summary>

## 숙소 찜 API

### 찜 등록

`POST /api/accommodationLikes/{accommodationId}`

Request Body는 없습니다.

Response `201 Created` data:

```json
{
  "likeId": 1,
  "userId": 1,
  "accommodationId": 10
}
```

### 찜 취소

`DELETE /api/accommodationLikes/{accommodationId}`

Response는 `200 OK`이며 data는 없습니다.

### 내 찜 목록 조회

`GET /api/accommodationLikes/me`

Response data:

```json
[
  {
    "accommodationId": 10,
    "accommodationName": "숙소명",
    "price": 100000
  }
]
```

</details>

<details>
<summary><strong>쿠폰 API</strong></summary>

## 쿠폰 API

### 쿠폰 목록 조회

`GET /api/coupons`

Response data 필드:

- `id`
- `name`
- `discountAmount`
- `startedAt`
- `endedAt`
- `status`

### 쿠폰 발급

`POST /api/coupons/{couponId}/issue`

Request Body는 없습니다. 응답 구조는 쿠폰 목록의 단일 항목과 같습니다.

### 내 쿠폰 목록 조회

`GET /api/coupon/me`

Response data 필드:

- `couponId`
- `couponName`
- `discountAmount`
- `issuedAt`
- `expiredAt`

> `couponId`라는 응답 필드에는 현재 `UserCoupon.id`가 들어갑니다. 실제 쿠폰 원본 ID가 필요한지 API 계약을 확인해야 합니다.

</details>

<details>
<summary><strong>예약 API</strong></summary>

## 예약 API

### 예약 생성

`POST /api/reservations`

Request Body:

| 필드 | 타입 | 필수 | 설명 |
|---|---|---:|---|
| `accommodationId` | Long | O | 예약할 숙소 ID |
| `userCouponId` | Long | X | 사용할 보유 쿠폰 ID |
| `checkInDate` | LocalDate | O | 오늘 또는 미래, `yyyy-MM-dd` |
| `checkOutDate` | LocalDate | O | 미래이며 체크인 이후 |

```json
{
  "accommodationId": 10,
  "userCouponId": 3,
  "checkInDate": "2026-07-10",
  "checkOutDate": "2026-07-12"
}
```

Response `201 Created` data 필드:

- 예약
  - `reservationId`
  - `reservationNumber`
  - `status`
  - `originalPrice`
  - `discountAmount`
  - `finalPrice`
  - `checkInDate`
  - `checkOutDate`
  - `createdAt`
- 결제 `paymentInfo`
  - `paymentId`
  - `paymentNumber`
  - `amount`
  - `status`
  - `paidAt`

현재 외부 PG 연동 없이 결제가 즉시 생성되고 예약 상태가 `CONFIRMED`로 변경됩니다.

### 내 예약 목록 조회

`GET /api/reservations/me`

Response data 필드:

- `reservationId`
- `reservationNumber`
- `accommodationId`
- `accommodationName`
- `checkInDate`
- `checkOutDate`
- `status`
- `createdAt`

### 예약 상세 조회

`GET /api/reservations/{reservationId}`

본인 예약만 조회할 수 있습니다. 숙소 정보, 선택적인 쿠폰 정보, 결제 정보가 함께 반환됩니다.

### 예약 취소 및 환불

`PATCH /api/reservations/{reservationId}/cancel`

Request Body:

```json
{
  "reason": "여행 일정 변경"
}
```

`reason`은 필수이며 최대 100자입니다. 응답에는 예약·결제·환불 ID와 상태, 환불액, 환불 시각이 포함됩니다.

</details>

<details>
<summary><strong>채팅 API</strong></summary>

## 채팅 API

### 상담방 생성

`POST /api/chat-rooms`

| 필드 | 타입 | 필수 | 설명 |
|---|---|---:|---|
| `accommodationId` | Long | X | 문의 대상 숙소 ID |
| `title` | String | O | 최대 100자 |

Response `201 Created` data 필드:

- `chatRoomId`
- `accommodationId`
- `title`
- `status`
- `createdAt`

### 내 상담방 목록 조회

`GET /api/chat-rooms/me`

Response data는 상담방 배열이며 각 항목은 다음 필드를 포함합니다.

- `chatRoomId`
- `accommodationId`
- `title`
- `status`
- `createdAt`

### 상담방 상세 조회

`GET /api/chat-rooms/{chatRoomId}`

현재 서비스 코드에서는 상담방을 만든 회원만 이 API를 조회할 수 있습니다.

Response data 필드:

- `chatRoomId`
- `accommodationId`
- `adminId`
- `title`
- `status`
- `createdAt`

### 메시지 이력 조회

`GET /api/chat-rooms/{chatRoomId}/messages`

| Query Parameter | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `cursor` | Long | 없음 | 이 ID보다 오래된 메시지 조회 |
| `size` | Integer | `20` | 코드에서 20~50 범위로 보정 |

회원 또는 배정된 관리자만 조회할 수 있습니다.

Response data:

- `messages`
- `nextCursor`
- `hasNext`

각 메시지는 다음 필드로 구성됩니다.

- `messageId`
- `senderId`
- `content`
- `messageType`
- `readAt`
- `createdAt`

</details>

<details>
<summary><strong>관리자 채팅 API</strong></summary>

## 관리자 채팅 API

### 상담방 목록 조회

`GET /api/admin/chat-rooms`

| Query Parameter | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `status` | Enum | 전체 | `WAITING`, `IN_PROGRESS`, `COMPLETED` |
| `page` | Integer | `0` | 음수는 0으로 보정 |
| `size` | Integer | `20` | 코드에서 20~50 범위로 보정 |

Response data:

- `content`
- `page`
- `size`
- `hasNext`
- `totalPages`
- `totalElements`

### 상담 수락

`PATCH /api/admin/chat-rooms/{chatRoomId}/accept`

상담방에 현재 관리자를 배정하고 상태를 `WAITING`에서 `IN_PROGRESS`로 변경합니다.

Response data 필드:

- `chatRoomId`
- `adminId`
- `status`

### 상담 완료

`PATCH /api/admin/chat-rooms/{chatRoomId}/complete`

배정된 관리자만 완료할 수 있습니다. 상태를 `COMPLETED`로 변경합니다.

Response data 필드:

- `chatRoomId`
- `adminId`
- `status`
- `updatedAt`

</details>

<details>
<summary><strong>WebSocket/STOMP API</strong></summary>

## WebSocket/STOMP API

### 연결 및 구독

| 동작 | Destination |
|---|---|
| WebSocket 연결 | `/ws` |
| 채팅방 구독 | `/sub/chat-rooms/{chatRoomId}` |
| 메시지 전송 | `/pub/chat-rooms/{chatRoomId}/messages` |

STOMP `CONNECT` 프레임에는 다음 네이티브 헤더를 전달해야 합니다.

```text
Authorization: Bearer {accessToken}
```

JavaScript STOMP 클라이언트 예시:

```javascript
const client = new Client({
  brokerURL: "ws://localhost:8080/ws",
  connectHeaders: {
    Authorization: `Bearer ${accessToken}`
  }
});
```

서버의 `WebSocketAuthInterceptor`는 `CONNECT` 시 `Authorization` 헤더를 읽어 JWT를 검증하고 사용자 ID와 역할을 WebSocket 세션의 `Principal`에 저장합니다.

이후 `SUBSCRIBE`와 `SEND` 요청은 이 인증 정보를 사용합니다.

메시지 전송 Payload:

```json
{
  "content": "문의 메시지입니다."
}
```

`content`는 필수이며 최대 1,000자입니다. `IN_PROGRESS` 상태의 채팅방에서 회원 또는 배정된 관리자만 전송할 수 있습니다.

</details>

<details>
<summary><strong>오류 응답 정책</strong></summary>

## 오류 응답 정책

오류 응답 정책은 `ErrorCode`와 `GlobalExceptionHandler`에 구현되어 있습니다.

| 예외 유형 | 처리 방식 |
|---|---|
| 비즈니스 예외 `CustomException` | 연결된 `ErrorCode`의 HTTP 상태·코드·메시지 반환 |
| 요청 DTO 검증 실패 | `400 VALIDATION_FAILED`와 필드별 오류 목록 반환 |
| 처리되지 않은 예외 | `500 INTERNAL_SERVER_ERROR` 반환 |

대표 오류 코드는 다음과 같습니다.

| HTTP Status | Error Code | 발생 예시 |
|---:|---|---|
| 400 | `VALIDATION_FAILED` | 필수값 또는 입력 형식 오류 |
| 400 | `INVALID_RESERVATION_DATE` | 체크인·체크아웃 날짜 오류 |
| 401 | `UNAUTHORIZED` | 토큰 없이 인증 API 또는 STOMP 연결 요청 |
| 401 | `INVALID_CREDENTIALS` | 이메일 또는 비밀번호 불일치 |
| 401 | `INVALID_TOKEN` | 유효하지 않거나 만료된 JWT |
| 403 | `FORBIDDEN` | 다른 사용자의 채팅방 접근 |
| 403 | `CHAT_MESSAGE_NOT_ALLOWED` | 진행 중이 아닌 상담방에 메시지 전송 |
| 404 | `USER_NOT_FOUND` | 존재하지 않는 회원 |
| 404 | `ACCOMMODATION_NOT_FOUND` | 존재하지 않는 숙소 |
| 404 | `RESERVATION_NOT_FOUND` | 없거나 본인 소유가 아닌 예약 |
| 404 | `COUPON_NOT_FOUND` | 존재하지 않는 쿠폰 |
| 404 | `CHAT_ROOM_NOT_FOUND` | 존재하지 않는 상담방 |
| 409 | `EMAIL_DUPLICATE` | 이미 가입된 이메일 |
| 409 | `ALREADY_RESERVED_DATE` | 기존 예약과 숙박 기간 중복 |
| 409 | `COUPON_SOLD_OUT` | 쿠폰 잔여 수량 없음 |
| 409 | `COUPON_ALREADY_ISSUED` | 동일 쿠폰 중복 발급 |
| 409 | `ACCOMMODATION_ALREADY_LIKED` | 동일 숙소 중복 찜 |
| 409 | `CHAT_ROOM_ALREADY_ASSIGNED` | 이미 관리자가 배정된 상담방 수락 |
| 500 | `INTERNAL_SERVER_ERROR` | 처리되지 않은 서버 예외 |

DTO 검증 실패 예시:

```json
{
  "status": 400,
  "code": "VALIDATION_FAILED",
  "message": "입력값이 올바르지 않습니다.",
  "data": [
    "email: 이메일 형식이 올바르지 않습니다."
  ]
}
```

</details>

## 확인이 필요한 부분

- TODO: 프로젝트 소스 일부의 한글 응답 메시지가 인코딩 문제로 깨져 있어 실제 응답 문구를 확인해야 합니다.
- TODO: `AccommodationStatus`는 JSON 변환 시 한글 설명값을 비교하는 코드가 있어 Query Parameter에 enum 이름과 한글 상태 중 무엇을 보내야 하는지 통합 테스트로 확인해야 합니다.