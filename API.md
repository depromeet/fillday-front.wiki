# 로그인

- 로그인 아이디 
- 로그인 토큰 
- 사용자 닉네임: ID 로 사용 **(사용할 oauth API에 따라서 필요 없을 수 있음)**

### 1. 회원가입 시 
POST, JSON 스트링
#### 예상 API
**URI**: `/daily/join`

**같이 보내는 데이터 예상 구조**
```javascript
// json 구조 사용 
{
  email: email, // string
  token: token, // string
  id: nickname, // string
}
```

### 2. 기기에서 처음 로그인 시
**현재 버전에서는 구현 불필요**
서버로부터 ID (nickname) 혹은 필요한 데이터 가져옴 
- 사용할 oauth API 에 따라서, name 정보가 제공될 경우 필요 없을 수 있음. 
- 현재 버전은 필요 없이, email을 id로 사용하도록 구현먼저 진행 하도록 하겠음. 

**URI**: `/daily/${email}`

**받아오길 기대하는 데이터 구조**
```javascript
{
  // id 등의 프로필 정보
}
```
### 3. 토큰 리프레쉬 됐을 때

토큰 리프레쉬가 된 경우에는 토큰 업데이트 필요

PUT, JSON 스트링으로 업데이트

**URI**: `/daily/${ID}/profile`
```javascript
{
  email: email, // string
  token: token, // string
  id: nickname, // string
}
```

# 기록 작성 

- 하루를 단위로 각 시간별 할 일/한일/몰입도/평가 를 기록
- 구현의 편의를 위해 개별 update가 아닌 bulk 업데이트를 기준으로 함 
- 아래에서 사용되는 ID들은 전부 email 을 의미함 (초기 버전), 향후 업데이트 될 경우 ID 사용

### 데이터 구조

- 시간단위 일
  - 히든 필드: 그날 날짜 Date
  - 시간: Number (0 - 23): 확장 가능성 있으므로 최대 4자리 가능해야함
  - 계획: String
  - 몰입도: Number (1 - 5)
  - 자기 기록: String
  - 전체 할일: 미정
- 하루 평가: String

- POST, PUT, GET 이 필요함
  - key 값: 계정 id와 날짜의 조합

### 1. 처음 입력할 때

POST 메소드, JSON 스트링
#### 처음 기록 API 예상 구조
**URI**: `/daily/${id}/post`

**같이 보내는 데이터**
```javascript
{
  날짜, 
  시간: {
    // 시간단위 일 구조 
  }, // 0 - 23 까지 반복
  ... ,
  하루평가
}
```

### 2. 수정 했을 때

POST 혹은 PUT 아무거나, JSON 스트링

#### 수정 API 예상 구조
현재 버전에서는 처음 입력과 같은 구조를 사용

**URI**: `/daily/${id}/update`

**같이 보내는 데이터**
```javascript
{
  날짜, 
  시간: {
    // 시간단위 일 구조 
  }, // 0 - 23 까지 반복
  ... ,
  하루평가
}
```

### 3. 데이터 읽어올 때 

GET, JSON 스트링

#### 읽기 API 예상 구조
**URI**: `/daily/${id}/get/${date:YYYY-MM-DD}`

**서버로부터 받아오길 기대하는 데이터 구조 초안**
```javascript
{
  날짜, 
  시간: {
    // 시간단위 일 구조 
  }, // 0 - 23 까지 반복
  ... ,
  하루평가
}
```