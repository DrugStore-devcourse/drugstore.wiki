# url규칙

- 모듈의 app_name 지정
    - `data_api` → ‘api’
    - `visualization` → ‘chart’
    - `web_pages` → ‘web’
    - `data_collection`은 백그라운드 작업으로 url 없음

- 기본규칙
1. URL은 명사로 구성되며, 리소스를 표현해야 합니다.
2. URL은 동사보다는 명사를 중심으로 합니다.
3. URL은 슬래시(/)로 구분되는 계층 구조여야 하며, 마지막에 슬래시가 포함되어서는 안 됩니다.
4. URL에서 사용되는 단어는 소문자로만 작성합니다.
5. URL에서 리소스의 식별자는 숫자보다는 문자열로 구성되어야 합니다.
6. URL에 동사를 사용해야 할 경우에는 HTTP Method를 이용합니다(GET, POST, PUT, DELETE 등).