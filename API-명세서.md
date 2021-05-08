# `/users`

### 회원가입

```java
POST /register
```

- Request

    ```java
    Body {
    	id: string,
    	nickname: string,
    	password: string,
    }
    ```

- Response

    ```java
    // success
    200 OK

    // fail
    400 Bad Request
    ```

### 로그인

```java
POST /login
```

- Request

    ```java
    Body {
    	id: string,
    	password: string,
    }
    ```

- Response

    ```java
    // success
    200 OK, { token: string }

    // fail
    400 Bad Request
    ```

### 사용중인 아이디인지 검사

```java
GET /exist/:id
```

- Request

    ```java
    Params {
    	id: string,
    }
    ```

- Response

    ```java
    // exist
    200 OK, { exist: true }

    // not exist
    200 OK, { exist: false }
    ```

### 로그인 중인 사용자의 정보 반환

```java
GET /me
```

- Request

    ```java
    User {
    	id: string,
    }
    ```

- Response

    ```java
    // success
    200 OK, { id: string, nickname: string }

    // fail
    400 Bad Request
    401 Unauthorized
    ```

### 닉네임 변경

```java
PUT /
```

- Request

    ```java
    Body {
    	nickname: string,
    }

    User {
    	id: string,
    }
    ```

- Response

    ```java
    // success
    200 OK

    // fail
    400 Bad Request
    401 Unauthorized
    ```

---

# `/operations`

해당 url을 통한 모든 요청은 다음의 정보를 요구한다.

```java
User {
	id: string,
}
```

### 작전 생성

```java
POST /
```

- Request

    ```java
    Body {
    	title: string;
      code: string;
      startDate: string;
      endDate: string;
      color: string;
    }
    ```

- Response

    ```java
    // success
    200 OK, { operation: Operation }

    // fail
    400 Bad Request
    401 Unauthorized
    ```

### 특정 아이디를 갖는 작전 반환

```java
GET /:id
```

- Request

    ```java
    Params {
    	id: number,
    }
    ```

- Response

    ```java
    // success
    200 OK, { operation: Operation }

    // fail
    400 Bad Request
    401 Unauthorized
    ```

### 특정 아이디를 갖는 작전 수정

```java
PUT /:id
```

- Request

    ```java
    Params {
    	id: number,
    }

    Body {
      title: string;
      code: string;
      startDate: string;
      endDate: string;
      color: string;
      adminId?: string;
    }
    ```

- Response

    ```java
    // success
    200 OK

    // fail
    400 Bad Request
    401 Unauthorized
    ```

### 특정 작전에 사용자 추가

```java
POST /user
```

- Request

    ```java
    Body {
    	id: string,
    	code: string,
    }
    ```

- Response

    ```java
    // success
    200 OK, { operation: Operation }

    // fail
    400 Bad Request
    401 Unauthorized
    ```

### 특정 작전에서 사용자 제거

```java
DELETE /user/:id
```

- Request

    ```java
    Params {
    	id: number,
    }
    ```

- Response

    ```java
    // success
    200 OK

    // fail
    400 Bad Request
    401 Unauthorized
    ```

---

# `/charts`

해당 url을 통한 모든 요청은 다음의 정보를 요구한다.

```java
User {
	id: string,
}
```

### 차트 생성

```java
POST /
```

- Request

    ```java
    Body {
    	operationId: number,
    }
    ```

- Response

    ```java
    // success
    200 OK

    // fail
    400 Bad Request
    401 Unauthorized
    ```

### 특정 작전, 특정 일자에 차트를 생성한 사용자 리스트 반환

```java
GET /:id/:date
```

- Request

    ```java
    Params {
    	id: number,
    	date: string,
    }
    ```

- Response

    ```java
    // success
    200 OK, { users: User[] }

    // fail
    400 Bad Request
    401 Unauthorized
    ```

---