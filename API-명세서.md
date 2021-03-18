# User (/users)

### `POST /register`: 회원가입
#### 요청
- body: id, name, password
#### 응답
- 성공: 200 Ok
- 실패: 400 Bad Request

### `POST /login`: 로그인
#### 요청
- body: id, name, password
#### 응답
- 성공: 200 Ok, { token }
- 실패: 404 Not Found

### `GET /exist/:id`: 아이디의 유효성 검사 (input focus out으로 사용)
#### 요청
- param: id
#### 응답
- 있음: 200 Ok, { exist: true }
- 없음: 200 OK, { exist: false }

---

# Operation (/operations)

토큰 분석하여 해당 user에 대한 필터링 동작

### `GET /`: 해당 사용자가 참여 중인 작전 모두 반환
#### 요청
- user: 토큰
#### 응답
- 성공: 200 Ok, { operations }
- 실패: 401 Unauthorized

### `POST /`: 해당 사용자를 admin으로 새로운 작전 생성
#### 요청
- user: 토큰
#### 응답
- 성공: 200 Ok, { operationId }
- 실패: 401 Unauthorized or 400 Bad Request(form 정보 부족)

### `GET /:id`: 해당 오퍼레이션에 대한 정보를 불러옴
### `PUT /:id`: 해당 오퍼레이션의 정보 수정 (Admin)
### `DELETE /:id`: 해당 오퍼레이션 삭제 (Admin)
토큰 분석하여 user-operation 관계에 있는 operation일 때에만 정상 동작
#### 요청
- user: 토큰
#### 응답
- 성공: 200 Ok, { operation }
- 실패: 401 Unauthorized or 400 Bad Request

### `PUT /join`: 해당 오퍼레이션에 참가
#### 요청
- user: 토큰
- body: operation id, password

#### 응답
- 성공: 200 ok
- 실패: 400 Bad request

### `PUT /leave`: 해당 오퍼레이션에서 탈퇴
#### 요청
- user: 토큰
- body: operation id
#### 응답
- 성공: 200 ok
- 실패: 400 Bad request

---

# Chart (/charts)

### `POST /`: 차트 생성
### `DELETE /`: 차트 삭제 (Admin)
#### 요청
- user: 토큰
#### 응답
- 성공: 200 Ok
- 실패: 401 Unauthorized or 400 Bad Request

### `GET /:operationid`: 요청한 작전의 차트를 모두 불러옴
#### 요청
- param: 작전 아이디
#### 응답
- 성공: 200 Ok
- 실패: 401 Unauthorized or 400 Bad Request