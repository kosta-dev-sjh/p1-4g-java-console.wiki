# 9. ERD

## USER

```text
USER (1) ── (1) HERO
```

## SKILL

```text
HERO (1) ── (N) HERO_SKILL
SKILL (1) ── (N) HERO_SKILL
```

## ITEM

```text
HERO (1) ── (N) INVENTORY
INVENTORY (N) ── (1) ITEM
SHOP (N) ── (1) ITEM
```

## ERD Diagram

```mermaid
erDiagram

    USER {
        INT user_id PK
        VARCHAR user_login_id
        VARCHAR user_pwd
        VARCHAR user_name
        DATETIME user_created_at
    }

    HERO {
        INT hero_id PK
        INT fk_user_id FK
        VARCHAR hero_name
        INT hero_level
        INT hero_exp
        INT hero_hp
        INT hero_mp
        INT hero_attack
        INT hero_defense
        INT hero_gem
        DATETIME hero_created_at
        INT hero_max_clear_stage
    }

    SHOP {
        INT shop_id PK
        INT fk_item_id FK
    }

    ITEM {
        INT item_id PK
        VARCHAR item_name
        ENUM item_type
        INT item_price_buy
        INT item_price_sell
        INT item_effect_hp
        INT item_effect_mp
        INT item_atk_bonus
        INT item_def_bonus
        ENUM item_grade
    }

    INVENTORY {
        INT inventory_id PK
        INT fk_hero_id FK
        INT fk_item_id FK
        INT inventory_quantity
        BOOLEAN inventory_is_equipped
    }

    SKILL {
        INT skill_id PK
        VARCHAR skill_name
        INT skill_damage
        INT skill_mp_cost
        INT skill_max_level
        INT skill_required_hero_level
        INT skill_upgrade_cost
    }

    HERO_SKILL {
        INT fk_hero_id FK
        INT fk_skill_id FK
        INT skill_level
    }

    MONSTER {
        INT monster_id PK
        VARCHAR monster_name
        INT monster_stage
        INT monster_hp
        INT monster_attack
        INT monster_defense
        INT monster_reward_exp
        INT monster_reward_gem
        INT fk_skill_id FK
        INT monster_skill_prob
    }

    QUEST {
        INT quest_id PK
        VARCHAR quest_name
        VARCHAR quest_info
        INT quest_target
        VARCHAR quest_type
    }

    QUEST_ING {
        INT fk_hero_id FK
        INT fk_quest_id FK
        BOOLEAN quest_ing_complete
        INT quest_ing_progress
    }

    USER ||--|| HERO : fk_user_id
    HERO ||--o{ INVENTORY : fk_hero_id
    ITEM ||--o{ INVENTORY : fk_item_id
    ITEM ||--o{ SHOP : fk_item_id
    HERO ||--o{ HERO_SKILL : fk_hero_id
    SKILL ||--o{ HERO_SKILL : fk_skill_id
    SKILL ||--o{ MONSTER : fk_skill_id
    HERO ||--o{ QUEST_ING : fk_hero_id
    QUEST ||--o{ QUEST_ING : fk_quest_id
```
