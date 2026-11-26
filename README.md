# OrderLab Python CI/CD

# 

# 프로젝트 소개

# 

# Python 기반 주문 관리 프로젝트로 Ruff, pytest, GitHub Actions를 활용하여 코드 품질 검사, 테스트 및 자동 배포를 구현한다.

# 

# 실습 내용

# 

# Level 1: 가격 및 수량 계산, 기본 CI

# 

# Level 2: 할인 및 배송비 계산, 경계값 및 예외 테스트

# 

# Level 3: CSV 매출 집계, Fixture 및 Coverage

# 

# Level 4: FastAPI 주문 관리 및 OS별 병렬 테스트

# 

# Level 5: 정적 HTML 보고서 자동 배포

# 

# 실행 환경

# 

# Python 3.14

# 

# Ruff

# 

# pytest

# 

# FastAPI

# 

# GitHub Actions

# 

# 실행 방법

# 

# python -m pip install -r requirements-dev.txt

# ruff check .

# ruff format --check .

# python -m pytest -q

# python -m pytest --cov=orderlab --cov-report=term-missing

# python generate\_report.py

# 

# CI/CD 실행 조건

# 

# Push 및 Pull Request 발생 시 코드 품질 검사와 테스트 실행

# 

# main 브랜치 Push에서 CI가 성공한 경우에만 자동 배포

# 

# CI 실패 시 배포 중단

# 

# 오류 및 해결 과정

# 

# 테스트 기댓값 오류: 실제 결과와 기댓값 비교 후 수정

# 

# Ruff 검사 오류: 자동 수정 및 포맷 정리

# 

# GitHub Pages 404 오류: Pages 설정 및 GitHub Actions 배포 설정 확인

# 

# 배포 주소

# 

# https://sungjaelee02-byte.github.io/orderlab-project/

