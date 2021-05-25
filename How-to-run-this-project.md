해당 프로젝트를 실행하는 방법입니다.

### 1. create .env

`./server/src/config` 디렉토리에 `.env` 파일을 생성합니다.

```shell
# 서버가 실행될 포트 번호
PORT=

# DBMS의 종류 (MySQL, PostgreSQL...)
DB_TYPE=

# DBMS Server의 주소
DB_HOST=

# DBMS Server의 포트 번호
DB_PORT=

# 데이터베이스명
DB_NAME=

# 데이터베이스 사용자명
DB_USERNAME=

# 데이터베이스 사용자 비밀번호
DB_PASSWORD=

# jwt token을 생성할 때 사용하는 secret key
SECRET_KEY=

# hash value 결과값의 지연을 위해 사용하는 값(integer)
SORT_ROUND=
```

### 2. install & run

root directory에서 다음을 실행한다.

```shell
# install server package
cd server/
npm install

# run server
npm start

# back to root
cd ../

# install client package
cd client/
npm install

# run client
npm run dev
```

