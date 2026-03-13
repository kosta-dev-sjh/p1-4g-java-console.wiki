# 11. Package Structure

## 패키지 구조

```text
app.mvc
├─ controller
│  ├─ UserController
│  ├─ HeroController
│  ├─ BattleController
│  ├─ ShopController
│  ├─ InventoryController
│  └─ QuestController
│
├─ exception
│  ├─ LoginException
│  └─ GameException
│
├─ model
│  ├─ dao
│  │  ├─ UserDAO
│  │  ├─ UserDAOImpl
│  │  ├─ HeroDAO
│  │  ├─ HeroDAOImpl
│  │  ├─ InventoryDAO
│  │  ├─ InventoryDAOImpl
│  │  ├─ MonsterDAO
│  │  ├─ MonsterDAOImpl
│  │  ├─ QuestDAO
│  │  ├─ QuestDAOImpl
│  │  ├─ ShopDAO
│  │  └─ ShopDAOImpl
│  │
│  ├─ dto
│  │  ├─ UserDTO
│  │  ├─ HeroDTO
│  │  ├─ ItemDTO
│  │  ├─ InventoryDTO
│  │  ├─ SkillDTO
│  │  ├─ HeroSkillDTO
│  │  ├─ MonsterDTO
│  │  ├─ QuestDTO
│  │  ├─ QuestIngDTO
│  │  └─ ShopDTO
│  │
│  ├─ service
│  │  ├─ UserService
│  │  ├─ BattleService
│  │  ├─ HeroService
│  │  ├─ InventoryService
│  │  ├─ QuestService
│  │  └─ ShopService
│  │
│  └─ enums
│     ├─ ItemType
│     ├─ ItemGrade
│     ├─ BattleResult
│     └─ QuestType
│
├─ session
│  └─ LoginSession
│
├─ util
│  ├─ DBManager
│  ├─ InputUtil
│  ├─ RandomUtil
│  └─ DiceUtil
│
├─ view
│  ├─ StartView
│  ├─ UserView
│  ├─ HeroView
│  ├─ InventoryView
│  ├─ BattleView
│  ├─ ShopView
│  └─ QuestView
│
├─ resources
│  └─ db.properties
│
└─ run
   └─ Main
```
