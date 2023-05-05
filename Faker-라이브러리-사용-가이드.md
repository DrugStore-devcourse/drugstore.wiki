<h1>Faker 라이브러리 사용 가이드</h1>
<h1>faker library</h1>
<p>좀 더 쉽고 빠르게 가짜 데이터를 얻을 수 있는 방법이 있어서 소개드리려고 합니다.</p>
<p>바로, Faker라는 라이브러리인데요. Faker를 사용하면 가짜 데이터를 정말 너무 간단하게 생성할 수 있습니다. 👍</p>
<h1><strong>패키지 임포트</strong></h1>
<pre><code class="language-python">from faker import Faker
</code></pre>
<h1>기본 사용법</h1>
<p>Faker() 객체를 실행한 후에 테스트 데이터를 생성하는 메서드를 호출합니다.</p>
<pre><code class="language-python">from faker import Faker

f = Faker()
</code></pre>
<h1>한글 locale 사용</h1>
<pre><code class="language-python">from faker import Faker

f = Faker('ko_KR')
</code></pre>
<h1>가짜 이름, 주소, IP, 프로필 생성</h1>
<pre><code class="language-python">from faker import Faker

fake = Faker(&quot;ko-KR&quot;)

fake.name()
# '한미경'

fake.address()
# '광주광역시 종로구 학동거리 (민석윤윤마을)'

fake.ipv4_private()
# '10.59.101.64'

fake.profile()
# {'job': '광석 및 석제품 가공기 조작원', 'company': '(주) 이', 'ssn': '690002-2669541', 'residence': '부산광역시 중구 가락68로 (지우김박리)', 'current_location': (Decimal('15.3446765blood_group': 'AB-', 'website': ['&lt;http://www.yu.com/&gt;'], 'username': 'baghyeonu', 'name': '김정수', 'sex': 'M', 'address': '울산광역시 영등포구 선릉거리', 'mail': 'ajeong@dreamwiz.co date(1960, 8, 25)}
</code></pre>
<h1>가짜 문장 생성</h1>
<pre><code class="language-python">fake.word()
# 'nemo'

fake.words()
# ['voluptatibus', 'doloribus', 'saepe']

fake.sentence()
# 'Ea consectetur soluta accusantium aperiam.'

fake.sentences()
# ['Consequuntur sed deserunt laborum molestiae provident.', 'Numquam recusandae corrupti voluptate autem libero commodi atque.', 'Eum repellat optio aspernatur voluptate fugit architecto.']

fake.paragraph()
# 'Natus tempore unde illum ipsa. Voluptate at quisquam saepe quisquam at. Explicabo veritatis tenetur natus.'

fake.text()
# 'A occaecati tempora beatae optio nihil. Est sapiente doloribus assumenda eaque ipsa autem.
</code></pre>
<h1><strong>매개변수를 활용한 더미 문장/문단 만들기</strong></h1>
<h1><strong>이 외 다른 항목</strong></h1>


항목 | 설명
-- | --
fake.name() | 이름
fake.address() | 주소
fake.postcode() | 우편 번호
fake.country() | 국가명
fake.company() | 회사명
fake.job() | 직업명
fake.phone_number() | 휴대 전화 번호
fake.email() | 이메일 주소
fake.user_name() | 사용자명
fake.pyint(min_value=0, max_value=100) | 0부터 100 사이의 임의의 숫자
fake.ipv4_private() | IP 주소
fake.text() | 임의의 문장 (※ 한글 임의의 문장은 fake.catch_phrase() 사용)
fake.color_name() | 색상명


<ul>
<li>
<p>참고</p>
<p>Faker 홈페이지(영문): <a href="https://faker.readthedocs.io/"><a href="https://faker.readthedocs.io">https://faker.readthedocs.io</a></a></p>
</li>
</ul>
# Faker 라이브러리 사용 가이드

# faker library

좀 더 쉽고 빠르게 가짜 데이터를 얻을 수 있는 방법이 있어서 소개드리려고 합니다. 

바로, Faker라는 라이브러리인데요. Faker를 사용하면 가짜 데이터를 정말 너무 간단하게 생성할 수 있습니다. 👍 

# **패키지 임포트**

```python
from faker import Faker
```

# 기본 사용법

Faker() 객체를 실행한 후에 테스트 데이터를 생성하는 메서드를 호출합니다.

```python
from faker import Faker

f = Faker()
```

# 한글 locale 사용

```python
from faker import Faker

f = Faker('ko_KR')
```

# 가짜 이름, 주소, IP, 프로필 생성

```python
from faker import Faker

fake = Faker("ko-KR")

fake.name()
# '한미경'

fake.address()
# '광주광역시 종로구 학동거리 (민석윤윤마을)'

fake.ipv4_private()
# '10.59.101.64'

fake.profile()
# {'job': '광석 및 석제품 가공기 조작원', 'company': '(주) 이', 'ssn': '690002-2669541', 'residence': '부산광역시 중구 가락68로 (지우김박리)', 'current_location': (Decimal('15.3446765blood_group': 'AB-', 'website': ['http://www.yu.com/'], 'username': 'baghyeonu', 'name': '김정수', 'sex': 'M', 'address': '울산광역시 영등포구 선릉거리', 'mail': 'ajeong@dreamwiz.co date(1960, 8, 25)}
```

# 가짜 문장 생성

```python
fake.word()
# 'nemo'

fake.words()
# ['voluptatibus', 'doloribus', 'saepe']

fake.sentence()
# 'Ea consectetur soluta accusantium aperiam.'

fake.sentences()
# ['Consequuntur sed deserunt laborum molestiae provident.', 'Numquam recusandae corrupti voluptate autem libero commodi atque.', 'Eum repellat optio aspernatur voluptate fugit architecto.']

fake.paragraph()
# 'Natus tempore unde illum ipsa. Voluptate at quisquam saepe quisquam at. Explicabo veritatis tenetur natus.'

fake.text()
# 'A occaecati tempora beatae optio nihil. Est sapiente doloribus assumenda eaque ipsa autem.
```

# **매개변수를 활용한 더미 문장/문단 만들기**

# **이 외 다른 항목**

| 항목 | 설명 |
| --- | --- |
| [fake.name](http://fake.name/)() | 이름 |
| fake.address() | 주소 |
| fake.postcode() | 우편 번호 |
| fake.country() | 국가명 |
| fake.company() | 회사명 |
| fake.job() | 직업명 |
| fake.phone_number() | 휴대 전화 번호 |
| fake.email() | 이메일 주소 |
| fake.user_name() | 사용자명 |
| fake.pyint(min_value=0, max_value=100) | 0부터 100 사이의 임의의 숫자 |
| fake.ipv4_private() | IP 주소 |
| fake.text() | 임의의 문장 (※ 한글 임의의 문장은 fake.catch_phrase() 사용) |
| fake.color_name() | 색상명 |

- 참고
    
    Faker 홈페이지(영문): [https://faker.readthedocs.io/](https://faker.readthedocs.io/)