Django Mini Project Convention Guide
1. Visual Studio Code 필수 확장 프로그램
1.1 Python 개발 필수 확장

Python (Microsoft): Python 언어 지원

코드 자동 완성, 린팅, 디버깅 등 기본 기능 제공
IntelliSense 지원으로 더 나은 코드 작성 경험


Pylance: Python 언어 서버

향상된 타입 검사
더 빠른 자동 완성과 코드 네비게이션


Django (Baptiste Darthenay): Django 템플릿 지원

Django 템플릿 문법 하이라이팅
Django 특화 스니펫 제공



1.2 코드 품질 관리 확장

Prettier: 코드 포매터

HTML, CSS, JavaScript 코드 자동 정렬
일관된 코드 스타일 유지


Black Formatter: Python 코드 포매터

PEP 8 기반의 자동 코드 포매팅
팀 전체의 일관된 코드 스타일 보장



2. Python 코딩 스타일 가이드
2.1 기본 규칙

PEP 8 스타일 가이드를 기본으로 준수
Black 포매터를 사용하여 자동 포매팅 적용

2.2 네이밍 컨벤션
pythonCopy# 클래스명: PascalCase
class UserProfile:
    pass

# 함수명: snake_case
def get_user_data():
    pass

# 변수명: snake_case
user_name = "John Doe"

# 상수: 대문자 snake_case
MAX_LENGTH = 100
2.3 들여쓰기와 공백

들여쓰기: 4칸 스페이스 사용
최대 줄 길이: 88자 (Black 기본값)
함수/클래스 정의 사이: 2줄 공백
클래스 내 메소드 사이: 1줄 공백

2.4 Import 규칙
pythonCopy# 표준 라이브러리
import os
import sys

# 서드파티 라이브러리
import django
from django.shortcuts import render
from django.http import HttpResponse

# 로컬 어플리케이션
from .models import User
from .forms import UserForm
2.5 주석 작성
pythonCopydef calculate_total(items):
    """
    주어진 아이템들의 총합을 계산합니다.

    Args:
        items (list): 계산할 아이템들의 리스트

    Returns:
        float: 계산된 총합
    """
    return sum(items)
2.6 Django 특화 규칙

모델 필드 정의 순서:

Relations
Choices
Database fields
Custom fields


URL 패턴 이름: 앱이름:기능이름
템플릿 경로: 앱이름/템플릿종류_기능이름.html

2.7 테스트 코드 규칙
pythonCopydef test_user_creation(self):
    """유저 생성 테스트"""
    user = User.objects.create(
        username="testuser",
        email="test@example.com"
    )
    self.assertEqual(user.username, "testuser")

[타입] 제목

본문

꼬리말



