# 11. Package Structure

## 패키지 구조

```text
com.kosta.console_rpg
│
├─ controller
│  ├─ UserController
│  ├─ HeroController
│  ├─ BattleController
│  ├─ ShopController
│  ├─ InventoryController
│  ├─ QuestController
│  └─ SkillController
│
├─ exception
│  ├─ DuplicationException
│  ├─ GameException
│  ├─ LoginFailException
│  ├─ NotEnoughGemException
│  ├─ NotEnoughHpException
│  └─ NotEnoughMpException
│
├─ model
│  │
│  ├─ dao
│  │  ├─ UserDAO / UserDAOImpl
│  │  ├─ HeroDAO / HeroDAOImpl
│  │  ├─ InventoryDAO / InventoryDAOImpl
│  │  ├─ MonsterDAO / MonsterDAOImpl
│  │  ├─ QuestDAO / QuestDAOImpl
│  │  ├─ ShopDAO / ShopDAOImpl
│  │  └─ SkillDAO / SkillDAOImpl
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
│  │  ├─ ShopDTO
│  │  ├─ BattleHeroDTO
│  │  ├─ BattlePotionDTO
│  │  └─ BattleActionResultDTO
│  │
│  ├─ enums
│  │  ├─ BattleActionType
│  │  ├─ BattleResult
│  │  └─ RewardResult
│  │
│  └─ service
│     ├─ UserService
│     ├─ HeroService
│     ├─ BattleService
│     ├─ InventoryService
│     ├─ QuestService
│     ├─ ShopService
│     └─ SkillService
│
├─ session
│  └─ LoginSession
│
├─ util
│  ├─ EncryptUtil
│  ├─ InputUtil
│  └─ RandomUtil
│
├─ view
│  ├─ StartView
│  ├─ LoginView
│  ├─ UserView
│  ├─ HeroView
│  ├─ InventoryView
│  ├─ BattleView
│  ├─ ShopView
│  ├─ QuestView
│  ├─ SkillUpgradeView
│  ├─ StageView
│  ├─ StoryView
│  ├─ FailView
│  ├─ skillView
│  ├─ MainView
│  └─ MainApp
│
└─ resources
   └─ db.properties
```
