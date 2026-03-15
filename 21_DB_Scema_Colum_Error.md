# 스키마 네이밍 오류

## 발생 날짜 : 2026-03-12

## 작성자 : 이진주

## 문제 상황
- 네이밍이 character인 테이블을 생성하려니 생성 불가

## 원인
- character명 예약어
- 에러로그: create table character(character_id int primary key)	Error Code: 1064. You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'character (  character_id int primary key )' at line 1	0.015 sec


## 해결 과정
- 문제를 해결하기 위해 수행한 과정 순서대로 작성
1. 예약어 사용불가 확인 후 팀 회의를 통해 예약어 변경
2. 기존 character명을 hero 네이밍으로 변경함으로써 모든 테이블의 네이밍 변경 반영
...

## 결과
- 테이블 명을 character에서 hero 변경 후 문제없이 생성
