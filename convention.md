# Django Mini Project Convention Guide

## 1. Visual Studio Code 필수 확장 프로그램

### 1.1 Python 개발 필수 확장
- **Python (Microsoft)**: Python 언어 지원
  - 코드 자동 완성, 린팅, 디버깅 등 기본 기능 제공
  - IntelliSense 지원으로 더 나은 코드 작성 경험

- **Pylance**: Python 언어 서버
  - 향상된 타입 검사
  - 더 빠른 자동 완성과 코드 네비게이션

- **Django (Baptiste Darthenay)**: Django 템플릿 지원
  - Django 템플릿 문법 하이라이팅
  - Django 특화 스니펫 제공

### 1.2 코드 품질 관리 확장
- **Prettier**: 코드 포매터
  - HTML, CSS, JavaScript 코드 자동 정렬
  - 일관된 코드 스타일 유지

- **Black Formatter**: Python 코드 포매터
  - PEP 8 기반의 자동 코드 포매팅
  - 팀 전체의 일관된 코드 스타일 보장

## 2. Python 코딩 스타일 가이드

### 2.1 기본 규칙
- PEP 8 스타일 가이드를 기본으로 준수
- Black 포매터를 사용하여 자동 포매팅 적용

### 2.2 네이밍 컨벤션
```python
# 클래스명: PascalCase
class UserProfile:
    pass

# 함수명: snake_case
def get_user_data():
    pass

# 변수명: snake_case
user_name = "John Doe"

# 상수: 대문자 snake_case
MAX_LENGTH = 100
```

### 2.3 들여쓰기와 공백
- 들여쓰기: 4칸 스페이스 사용
- 최대 줄 길이: 88자 (Black 기본값)
- 함수/클래스 정의 사이: 2줄 공백
- 클래스 내 메소드 사이: 1줄 공백

### 2.4 Import 규칙
```python
# 표준 라이브러리
import os
import sys

# 서드파티 라이브러리
import django
from django.shortcuts import render
from django.http import HttpResponse

# 로컬 어플리케이션
from .models import User
from .forms import UserForm
```

### 2.5 주석 작성
```python
def calculate_total(items):
    """
    주어진 아이템들의 총합을 계산합니다.

    Args:
        items (list): 계산할 아이템들의 리스트

    Returns:
        float: 계산된 총합
    """
    return sum(items)
```

### 2.6 Django 특화 규칙
- 모델 필드 정의 순서:
  1. Relations
  2. Choices
  3. Database fields
  4. Custom fields
- URL 패턴 이름: `앱이름:기능이름`
- 템플릿 경로: `앱이름/템플릿종류_기능이름.html`

### 2.7 테스트 코드 규칙
```python
def test_user_creation(self):
    """유저 생성 테스트"""
    user = User.objects.create(
        username="testuser",
        email="test@example.com"
    )
    self.assertEqual(user.username, "testuser")
```
# Black Formatter 가이드

## 1. Black 소개
Black은 "타협하지 않는(uncompromising)" Python 코드 포매터입니다. 코드를 일관된 스타일로 자동 변환하여 팀 전체의 코드 스타일을 통일시켜줍니다.

## 2. 설치 방법
```bash
# pip를 이용한 설치
pip install black

# poetry를 이용한 설치
poetry add black --dev
```

## 3. 주요 특징
- 최대 줄 길이 88자 (기본값)
- 문자열은 큰따옴표로 통일
- 들여쓰기는 4칸 스페이스
- 함수/클래스 사이 2줄 공백
- PEP 8 기반 스타일

## 4. 사용 예시

### 4.1 포매팅 전 코드
```python
def hello_world   (    x,y   ):
    if x    ==1: return 'Hello!'
    
    return """
        Multi-line 
        string
        """

def another_function(x,y,z=None,):
    return {'x':x,'y':y,'z':z}
```

### 4.2 포매팅 후 코드
```python
def hello_world(x, y):
    if x == 1:
        return "Hello!"

    return """
        Multi-line 
        string
        """


def another_function(x, y, z=None):
    return {"x": x, "y": y, "z": z}
```

## 5. 설정 방법

### 5.1 pyproject.toml 설정
```toml
[tool.black]
line-length = 88
target-version = ['py37']
include = '\.pyi?$'
extend-exclude = '''
# A regex preceded with ^/ will apply only to files and directories
# in the root of the project.
^/foo.py  # exclude a file named foo.py in the root of the project
'''
```

### 5.2 VSCode 설정
```json
{
    "python.formatting.provider": "black",
    "editor.formatOnSave": true,
    "python.formatting.blackArgs": [
        "--line-length",
        "88"
    ]
}
```

## 6. 명령어 사용법
```bash
# 단일 파일 포매팅
black file.py

# 디렉토리 전체 포매팅
black .

# 변경 사항 미리보기
black --diff file.py

# 특정 줄 길이 지정
black --line-length 100 file.py
```

## 7. 주의사항
- Black은 코드를 수정하기 전에 백업을 권장
- Git과 함께 사용할 때는 커밋 전에 포매팅 권장
- 프로젝트 전체에 일괄 적용 시 주의 필요
- 일부 코드는 의도적으로 포매팅을 피해야 할 수 있음

## 8. Black 무시하기
```python
# fmt: off
my_list = [
    1,    2,
    3,    4,
]
# fmt: on
```

## 3. Git 관리 가이드

### 3.1 브랜치 전략
- **main**: 제품 출시 브랜치
- **develop**: 개발 중인 브랜치
- **feature/**: 기능 개발 브랜치
  - 예: `feature/login`, `feature/board`
- **hotfix/**: 긴급 버그 수정 브랜치
  - 예: `hotfix/login-error`

### 3.2 Git 커밋 메시지 컨벤션
```
[타입] 제목

본문

꼬리말
```

#### 커밋 타입
- ✨ `feat`: 새로운 기능 추가
- 🐛 `fix`: 버그 수정
- 💄 `style`: 코드 스타일 수정 (공백, 세미콜론 등)
- 📝 `docs`: 문서 수정
- ♻️ `refactor`: 코드 리팩토링
- ✅ `test`: 테스트 코드 추가/수정
- 📦 `chore`: 빌드, 패키지 매니저 설정

#### 예시
```
[feat] 로그인 기능 구현

- OAuth2.0을 이용한 소셜 로그인 구현
- 로그인 후 JWT 토큰 발급 기능 추가

Resolves: #123
See also: #456
```

### 3.3 Git 이모지 가이드
| 이모지 | 코드 | 설명 |
|--------|------|------|
| ✨ | `:sparkles:` | 새 기능 |
| 🐛 | `:bug:` | 버그 수정 |
| 📝 | `:memo:` | 문서 추가/수정 |
| ♻️ | `:recycle:` | 코드 리팩토링 |
| 🎨 | `:art:` | 코드 구조/형태 개선 |
| ⚡️ | `:zap:` | 성능 개선 |
| 🔧 | `:wrench:` | 구성 파일 수정 |
| 🔥 | `:fire:` | 코드/파일 삭제 |
| ✅ | `:white_check_mark:` | 테스트 추가/수정 |

### 3.4 Pull Request 가이드
#### PR 제목 형식
```
[타입] 작업내용 #이슈번호
```

#### PR 본문 템플릿
```markdown
## 작업 내용
- 구현 내용 요약
- 스크린샷 (UI 변경시)

## 테스트 체크리스트
- [ ] 테스트1
- [ ] 테스트2

## 참고 사항
- 리뷰어가 알아야 할 내용
```

### 3.5 Git 작업 프로세스
1. 이슈 생성
2. 작업 브랜치 생성
   ```bash
   git checkout -b feature/login
   ```
3. 작업 후 커밋
   ```bash
   git add .
   git commit -m "[feat] 로그인 기능 구현"
   ```
4. 원격 저장소에 푸시
   ```bash
   git push origin feature/login
   ```
5. PR 생성 및 코드 리뷰
6. 승인 후 머지

### 3.6 Git 커밋 시 주의사항
- 하나의 커밋은 하나의 논리적 변경사항만 포함
- 빌드 오류가 없는 상태에서만 커밋
- 민감한 정보(API 키, 비밀번호 등) 커밋 금지
- `.gitignore` 파일 관리 철저