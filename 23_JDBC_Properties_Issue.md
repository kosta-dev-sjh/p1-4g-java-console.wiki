# db.properties 보안 정보 유출

## 발생 날짜 : 2026-03-12

## 작성자 : 홍준화

## 문제 상황
- git merge 시 db.properties 파일이 같이 올라감 

## 원인
- db.properties 파일이 repo에 이미 commit 되어 있었기 떄문에
  .gitignore는 이미 traking 된 파일을 막지 못하여서 문제가 발생함

## 해결 과정
1. git rm --cached -r src/**/db.properties  
   git traking에서 db.properties 파일 제거

2. git commit -> push -> merge

3. AWS RDS의 Master password 수정

## 결과
- db.properties 파일이 같이 올라가지않아 보안 정보 유출을 막음