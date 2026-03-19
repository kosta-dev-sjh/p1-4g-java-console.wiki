# 8. Data Dictionary

## user

| 컬럼명 | 타입 | KEY | NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| user_id | INT | PK | N | AUTO_INCREMENT | 사용자 고유 식별자 |
| user_login_id | VARCHAR(30) | UK | N |  | 로그인 아이디 (중복 불가) |
| user_pwd | VARCHAR(64) |  | N |  | SHA-256 비밀번호 |
| user_name | VARCHAR(10) |  | N |  | 게임 내 닉네임 |
| user_created_at | DATETIME |  | N | CURRENT_TIMESTAMP | 사용자 계정 생성 일시 |

## hero

| 컬럼명 | 타입 | KEY | NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| hero_id | INT | PK | N | AUTO_INCREMENT | 캐릭터 고유 식별자 |
| fk_user_id | INT | FK, UNIQUE | N |  | 사용자 고유 식별자 |
| hero_name | VARCHAR(30) |  | N | shell | 캐릭터 이름 |
| hero_level | INT |  | N | 1 | 캐릭터 레벨 |
| hero_exp | INT |  | N | 0 | 현재 경험치 |
| hero_hp | INT |  | N | 100 | 현재 체력 |
| hero_mp | INT |  | N | 50 | 현재 마력 |
| hero_attack | INT |  | N | 10 | 공격력 |
| hero_defense | INT |  | N | 5 | 방어력 |
| hero_gem | INT |  | N | 0 | 젬 (소지금 / 인게임 재화) |
| hero_created_at | DATETIME |  | N | CURRENT_TIMESTAMP | 캐릭터 생성 일시 |
| hero_max_clear_stage | INT |  | N | 0 | 현재까지 클리어한 최고 스테이지 번호 (재도전 시 감소하지 않음) |

## shop

| 컬럼명 | 타입 | KEY | NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| shop_id | INT | PK | N | AUTO_INCREMENT | 상점 식별자 |
| fk_item_id | INT | FK | N |  | 아이템 식별자 |

## item

| 컬럼명 | 타입 | KEY | NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| item_id | INT | PK | N | AUTO_INCREMENT | 아이템 식별자 |
| item_name | VARCHAR(30) |  | N |  | 아이템명 |
| item_type | ENUM('POTION','WEAPON','ARMOR') |  | N |  | 아이템 타입 |
| item_price_buy | INT |  | N |  | 구매가 |
| item_price_sell | INT |  | N |  | 판매가 |
| item_effect_hp | INT |  | Y |  | 소비 효과 |
| item_effect_mp | INT |  | Y |  | 소비 효과 |
| item_atk_bonus | INT |  | Y |  | 장비 보너스 |
| item_def_bonus | INT |  | Y |  | 장비 보너스 |
| item_grade | ENUM('NORMAL','EPIC','LEGEND') |  | Y |  | 장비 아이템 등급 |

## inventory

| 컬럼명 | 타입 | KEY | NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| inventory_id | INT | PK | N | AUTO_INCREMENT | 인벤토리 식별자 |
| fk_hero_id | INT | FK | N |  | 캐릭터 식별자 |
| fk_item_id | INT | FK | N |  | 아이템 식별자 |
| inventory_quantity | INT |  | N | 1 | 수량 (0 이상) |
| inventory_is_equipped | BOOLEAN |  | N | FALSE | WEAPON/ARMOR만 TRUE 가능, POTION은 항상 FALSE |

## skill

| 컬럼명 | 타입 | KEY | NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| skill_id | INT | PK | N | AUTO_INCREMENT | 스킬 식별자 |
| skill_name | VARCHAR(30) |  | N |  | 스킬명 |
| skill_damage | INT |  | N |  | 기본 데미지 |
| skill_mp_cost | INT |  | N |  | MP 소모 |
| skill_max_level | INT |  | N |  | 스킬 최대 강화 레벨 |
| skill_required_hero_level | INT |  | N |  | 사용 가능한 캐릭터 레벨 |
| skill_upgrade_cost | INT |  | N |  | 스킬 강화 비용 |

## hero_skill

| 컬럼명 | 타입 | KEY | NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| fk_hero_id | INT | FK, PK | N |  | 캐릭터 식별자 |
| fk_skill_id | INT | FK, PK | N |  | 스킬 식별자 |
| skill_level | INT |  | N | 1 | 현재 스킬 레벨 |

## monster

| 컬럼명 | 타입 | KEY | NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| monster_id | INT | PK | N | AUTO_INCREMENT | 몬스터 식별자 |
| monster_name | VARCHAR(30) |  | N |  | 몬스터명 |
| monster_stage | INT |  | N |  | 스테이지 |
| monster_hp | INT |  | N |  | HP |
| monster_attack | INT |  | N |  | 공격력 |
| monster_defense | INT |  | N |  | 방어력 |
| monster_reward_exp | INT |  | N |  | 보상 경험치 |
| monster_reward_gem | INT |  | N |  | 보상 골드 |
| fk_skill_id | INT | FK | N |  | 스킬 식별자 |
| monster_skill_prob | INT |  | N |  | 스킬 사용 확률 |

## quest

| 컬럼명 | 타입 | KEY | NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| quest_id | INT | PK | N | AUTO_INCREMENT | 업적 식별자 |
| quest_name | VARCHAR(20) |  | N |  | 업적명 |
| quest_info | VARCHAR(30) |  | N |  | 업적 내용(설명) |
| quest_target | INT |  | N |  | 업적 목표 수치 |
| quest_type | VARCHAR(20) |  | N |  | 퀘스트 종류 |

## quest_ing

| 컬럼명 | 타입 | KEY | NULL | 기본값 | 설명 |
| --- | --- | --- | --- | --- | --- |
| fk_hero_id | INT | FK, PK | N |  | 캐릭터 식별자 |
| fk_quest_id | INT | FK, PK | N |  | 업적 식별자 |
| quest_ing_complete | BOOLEAN |  | N | FALSE | 업적 완료 여부 |
| quest_ing_progress | INT |  | N | 0 | 업적 진행도 |