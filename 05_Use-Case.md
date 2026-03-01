# Use Case

본 문서는 기능 정의(UC)를 기준으로 유스케이스 다이어그램을 구성하기 위한
**유스케이스 목록 + 관계(include / extend) + Mermaid 다이어그램**만을 포함한다.  
(각 UC 상세 명세서는 별도 문서에서 관리한다.)

---

## 05-1. 유스케이스 목록

- **UC-01** 회원가입
- **UC-02** 로그인
- **UC-03** 로그아웃
- **UC-04** 캐릭터 생성
- **UC-05** 게임 시작
- **UC-06** 캐릭터 리셋
- **UC-07** 전투 수행
- **UC-08** 상점 이용
- **UC-09** 인벤토리 관리
- **UC-10** 스킬 조회
- **UC-11** 스킬 강화
- **UC-12** 업적(도전과제) 조회
- **UC-13** 저장 (수동/자동 통합)
- **UC-14** 로드
- **UC-15** 프로그램 종료
- **UC-16** 엔딩 출력

---

## 05-2. 관계 정의

### `<<include>>` (반드시 실행)

- **UC-07 전투 수행**
  - `<<include>>` 전투 행동 및 결과 처리
- **UC-08 상점 이용**
  - `<<include>>` 아이템 목록 및 소지 골드 조회
- **UC-09 인벤토리 관리**
  - `<<include>>` 보유 아이템 및 장착 상태 조회
- **UC-03 로그아웃**
  - `<<include>>` **UC-13 저장** *(로그아웃 시 진행 상태 저장은 항상 수행)*

### `<<extend>>` (조건부 실행)

- **UC-11 스킬 강화**
  - `<<extend>>` UC-10 스킬 조회 *(강화 조건 충족 시에만)*
- **UC-13 저장**
  - `<<extend>>` UC-07 전투 수행 *(승리(스테이지 클리어) 시 자동 저장)*
- **UC-16 엔딩 출력**
  - `<<extend>>` UC-07 전투 수행 *(최종 스테이지 + 업적 조건 만족 시)*
- **아이템 구매/판매**
  - `<<extend>>` UC-08 상점 이용

---

## 05-3. 유스케이스 다이어그램 (Mermaid)

```mermaid
flowchart LR
    %% Actor
    Player((사용자))
    
    %% 그룹 1: 시스템 진입
    subgraph System_Auth [계정 관리]
        direction TB
        UC01([UC-01 회원가입])
        UC02([UC-02 로그인])
        UC03([UC-03 로그아웃])
    end
    
    %% 그룹 2: 로비 (게임 준비)
    subgraph System_Lobby [로비 / 준비 상태]
        direction TB
        UC04([UC-04 캐릭터 생성])
        UC05([UC-05 게임 시작])
        UC06([UC-06 캐릭터 리셋])
        
        NoteReset>제약: 2차 확인 필수, DB Cascade 삭제] -.-> UC06
    end
    
    %% 그룹 3: 인게임 로직
    subgraph System_InGame [인게임 핵심 상태 / 조건 : 로그인 상태]
        direction TB
        NoteInGame>공통 조건: 캐릭터 데이터 로드 완료] -.-> UC07
        
        UC07([UC-07 전투 수행])
        UC08([UC-08 상점 이용])
        UC09([UC-09 인벤토리 관리])
        UC10([UC-10 스킬 조회])
        UC11([UC-11 스킬 강화])
        UC12([UC-12 업적 조회])
        UC13([UC-13 수동/자동 저장])
        UC16([UC-16 엔딩 출력])
        
        %% Include 관계
        UC07_Inc([전투 행동 및 결과 처리])
        UC07 -- "|include|" --> UC07_Inc
        
        UC08_Inc([아이템/소지 골드 조회])
        UC08 -- "|include|" --> UC08_Inc
        UC09 -- "|include|" --> UC08_Inc

        UC03 -- "|include|" --> UC13
        
        %% Extend 관계
        UC16 -- "|extend|" --> UC07
        
        UC08_Ext1([아이템 구매 및 판매])
        UC08_Ext1 -- "|extend|" --> UC08

        UC11 -- "|extend|" --> UC10
        UC13 -- "|extend|" --> UC07
        
        %% 트랜잭션 메모
        NoteShop>중요: 재화/아이템 트랜잭션 동시 처리] -.-> UC08_Ext1
    end

    %% 사용자 연결선 (가독성을 위해 대표 기능만 연결)
    Player --- UC01
    Player --- UC02
    Player --- UC05
    Player --- UC07
    Player --- UC08
    Player --- UC09
    Player --- UC10
    Player --- UC12
    Player --- UC13