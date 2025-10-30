에러 코드는 코드 형식으로 반환

ex) `{$TYPE}_ERROR_{$NUMBER}`

### 회원가입
| 정상 201 | 회원가입 성공 | JOIN_SUCCESS |
|---------|--------------|--|
| 실패 400 | 필수 필드 누락 | SIGNUP_ERROR_001
| 실패 400 | 이름이 정책을 만족하지 않음 | SIGNUP_ERROR_002
| 실패 400 | 비밀번호가 정책을 만족하지 않음 | SIGNUP_ERROR_003
| 실패 400 | 이메일 형식이 올바르지 않음 | SIGNUP_ERROR_004
| 실패 400 | 중복된 이메일로 회원가입 시도 | SIGNUP_ERROR_005
| 실패 400 | 약관 동의 누락 | SIGNUP_ERROR_006
| 실패 400 | 중복된 로그인ID로 회원가입 시도 | SIGNUP_ERROR_007
| 실패 400 | 중복된 휴대폰번호로 회원가입 시도 | SIGNUP_ERROR_008
| 실패 400 | 로그인ID가 정책을 만족하지 않음 | SIGNUP_ERROR_009
| 실패 400 | 휴대폰번호 형식이 올바르지 않음 | SIGNUP_ERROR_010
| 실패 400 | 유효성 검사 오류 | SIGNUP_ERROR_011

### 로그인
| 정상 200 | 로그인 성공, Access/Refresh Token 발급 | LOGIN_SUCCESS |
-- | -- | --
| 실패 400 | 필수 필드 누락 | LOGIN_ERROR_001
| 실패 401 | 존재하지 않는 아이디 | LOGIN_ERROR_002
| 실패 401 | 비밀번호 불일치 | LOGIN_ERROR_003

### 토큰 발급 / 검증
| 정상 200 | 유효한 토큰으로 요청 성공 | AUTH_SUCCESS |
| -- | -- | -- |
| 실패 400 | Access Token 누락| AUTH_ERROR_001
| 실패 401 | 만료된 Access Token | AUTH_ERROR_002
| 실패 401 | 위조된 Access Token | AUTH_ERROR_003

### 토큰 갱신
| 정상 200 | Access/Refresh Token 발급 | AUTH_RENEWAL_SUCCESS |
| -- | -- | -- |
| 실패 400 | Refresh Token 누락 | AUTH_ERROR_004
| 실패 401 | Refresh Token 만료 | AUTH_ERROR_005
| 실패 401 | 위조된 Refresh Token | AUTH_ERROR_006

### My 냉장고 조회
| 정상 200 | 로그인한 사용자가 자신의 냉장고를 조회 | |
-- | -- | --
| 실패 400 | 요청 파라미터가 잘못됨 | REFRIGERATOR_ERROR_001
| 실패 401 | 로그인하지 않은 상태로 요청 | REFRIGERATOR_ERROR_002
| 실패 403 | 다른 사용자의 냉장고를 조회하려 함 | REFRIGERATOR_ERROR_003
| 실패 404 | 냉장고 데이터가 존재하지 않음 | REFRIGERATOR_ERROR_004

### 재료 추가
| 정상 201 | DB에 등록된 재료를 선택해 냉장고에 추가 | |
-- | -- | --
| **정상 201** | **DB에 등록되지 않은 재료를 수동으로 입력해 추가** | |
| 실패 400 | 재료명 누락 | INGREDIENT_ERROR_005
| 실패 401 | 로그인하지 않은 사용자 요청 | INGREDIENT_ERROR_006
| 실패 403 | 다른 사용자의 냉장고에 추가 시도 | INGREDIENT_ERROR_007


### 재료 삭제
| 정상 200 | 사용자가 자신의 냉장고에서 재료 삭제 | |
-- | -- | --
| 실패 400 | 잘못된 재료 ID | INGREDIENT_ERROR_008
| 실패 401 | 로그인하지 않은 사용자가 요청 | INGREDIENT_ERROR_009
| 실패 403 | 다른 사용자의 냉장고 재료 삭제 시도 | INGREDIENT_ERROR_010
| 실패 404 | 해당 재료가 냉장고에 존재하지 않음 (이미 삭제 or 등록되지 않음) | INGREDIENT_ERROR_011

### 레시피 생성
| 정상 200 | 로그인한 사용자가 냉장고의 재료로 레시피 생성 요청 | |
|------|------|-----------|
| **정상 204** | **냉장고에 재료가 없어서 생성 가능한 레시피 없음** | |
| 실패 400 | 요청 형식 오류 | RECIPE_ERROR_001
| 실패 401 | 로그인하지 않은 사용자의 요청 | RECIPE_ERROR_002
| 실패 403 | 다른 사용자의 냉장고로 요청 | RECIPE_ERROR_003
| 실패 404 | 냉장고 정보가 존재하지 않음 | RECIPE_ERROR_004


### 재료 / 요리 추천
| 정상 200 | 로그인한 사용자가 추천 버튼을 클릭해, 부족한 재료와 추천 요리를 요청 | |
|------|------|-----------|
| 실패 400 | 요청 형식 오류 | RECOMMENDATION_ERROR_001
| 실패 401 | 로그인하지 않은 사용자의 요청 | RECOMMENDATION_ERROR_002
| 실패 403 | 다른 사용자의 냉장고로 요청 | RECOMMENDATION_ERROR_003
| 실패 404 | 냉장고 정보가 존재하지 않음 | RECOMMENDATION_ERROR_004

### 공통
| 정상 400 | 유효성 검사 실패 | COMMON_001|
|------|------|-----------|
| 실패 400 | 알 수 없는 오류 발생 | COMMON_999