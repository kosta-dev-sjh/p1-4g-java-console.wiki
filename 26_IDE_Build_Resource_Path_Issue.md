# VS Code와 Eclipse 빌드 경로 차이로 인한 리소스 파일 인식 오류

## 발생 날짜 : 2026-03-19

## 작성자 : 송정현

## 문제 상황

- 콘솔 출력 폰트를 확인하기 위해 VS Code에서 작업하던 프로젝트를 Eclipse에서도 실행해 보았다.
- 이후 다시 VS Code로 돌아와 실행했는데 Java 버전 관련 오류가 발생하였다.
- 일부 클래스는 Java 21로 컴파일되어 있었지만 VS Code 실행 환경은 Java 17로 잡혀 있어 버전 충돌이 발생하였다.
- `bin` 폴더를 정리한 뒤에는 메인 클래스를 찾지 못하는 오류가 발생하였다.
- 다시 빌드하는 과정에서 `db.properties` 파일 관련 오류가 이어졌고, 로그인 시 DB 연결 단계에서 `NullPointerException`이 발생하였다.

## 원인

- VS Code와 Eclipse가 같은 프로젝트를 각각 다시 빌드하면서 기존 `bin` 폴더 안의 파일과 새로 생성되는 파일이 서로 충돌하였다.
- VS Code 내부 Java 실행 환경이 Java 17로 설정되어 있어 Java 21로 컴파일된 클래스 파일을 읽지 못했다.
- Eclipse에서 `resources` 폴더를 source folder로 다시 지정하는 과정에서 `db.properties` 파일 복사 위치가 변경되었다.
- 기존 build 결과물이 남아 있는 상태에서 새 파일이 같은 위치로 복사되면서 build 오류가 발생하였다.
- 코드에서는 `db.properties`를 `"db.properties"` 경로로 읽고 있었는데, 중간에 실제 위치가 달라지면서 파일을 찾지 못하는 상황이 발생하였다.

### 에러 메시지

```
UnsupportedClassVersionError
Resource already exists on disk: '/p1-4g-java-console/bin/db.properties'
java.lang.NullPointerException: inStream parameter is null 
```

### 해결 과정

1. VS Code Java 설정에서 JDK 실행 버전을 Java 21로 변경하였다.
2. 기존 `bin` 폴더를 삭제하여 이전 빌드 파일을 정리하였다.
3. Eclipse에서 `resources` 폴더를 Build Path에 포함시켰다.
4. 프로젝트를 다시 Clean Build 하여 전체 클래스를 재생성하였다.
5. `bin` 폴더 안에 `db.properties` 파일이 정상 생성되는지 확인하였다.
6. `DBManager`에서 사용하는 설정 파일 경로가 현재 구조와 맞는지 다시 점검하였다.
7. VS Code와 Eclipse 모두 다시 실행하여 정상 동작 여부를 확인하였다.

## 결과

- Java 버전 충돌이 해결되어 클래스 실행 오류가 사라졌다.
- `db.properties` 파일이 정상적으로 인식되었고 DB 연결이 다시 정상 동작하였다.
- 로그인 기능을 포함한 전체 실행 흐름이 정상 복구되었다.
- 이후 IDE를 번갈아 사용할 경우 먼저 Java 버전, build 결과물, 리소스 파일 위치를 함께 확인하도록 관리 기준을 정리하였다.
