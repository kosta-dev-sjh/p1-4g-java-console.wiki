# 10. Class Diagram

## 1. Mermaid Class Diagram

### 1.1 로그인 + User + Hero

```mermaid
classDiagram

class UserView {
  +loginView()
  +registerView()
}

class UserController {
  +login()
  +register()
}

class UserService {
  +login(String loginId, String pwd)
  +register(UserDTO user)
}

class UserDAO {
  <<interface>>
  +selectUser(String loginId) UserDTO
  +checkUserDuplication(String id) int
  +insertUser(UserDTO user) void
}

class UserDTO {
  -userId : int
  -userLoginId : String
  -userPwd : String
  -userName : String
  -userCreatedAt : LocalDateTime
}

class HeroDAO {
  <<interface>>
  +selectHeroByUserId(int userId) HeroDTO
  +insertHero(HeroDTO hero) void
  +resetHero(int heroId) void
  +updateClearStage(int heroId, int stage) void
  +updateHeroGem(int heroId, int gem) void
}

class HeroDTO {
  -heroId : int
  -fkUserId : int
  -heroName : String
  -heroLevel : int
  -heroExp : int
  -heroHp : int
  -heroMp : int
  -heroAttack : int
  -heroDefense : int
  -heroGem : int
  -heroMaxClearStage : int
}

class LoginSession {
  <<singleton>>
  -instance : LoginSession
  -currentHero : HeroDTO
  +getInstance() LoginSession
  +getCurrentHero() HeroDTO
  +setCurrentHero(HeroDTO hero)
  +clear()
}

UserView --> UserController
UserController --> UserService
UserService --> UserDAO
UserService --> HeroDAO

UserDAO --> UserDTO
HeroDAO --> HeroDTO

LoginSession --> HeroDTO
```

### 1.2 Inventory + Item + Shop

```mermaid
classDiagram

class InventoryView {
  +inventoryMenu()
}

class InventoryController {
  +showInventory()
  +equipItem()
  +useItem()
}

class InventoryService {
  +loadInventory(int heroId)
  +equipItem(int heroId, int itemId)
  +useItem(int heroId, int inventoryId)
}

class InventoryDAO {
  <<interface>>
  +selectInventoryByHeroId(int heroId) List~InventoryDTO~
  +equipItem(int heroId, int itemId) void
  +unequipItem(int heroId, int itemId) void
  +updateUsedPotion(int heroId, int inventoryId) void
  +insertItem(int heroId, int itemId) void
  +selectInventoryItem(int heroId, int itemId) InventoryDTO
  +updateQuantity(int heroId, int itemId, int quantity) void
}

class InventoryDTO {
  -inventoryId : int
  -fkHeroId : int
  -fkItemId : int
  -inventoryQuantity : int
  -inventoryIsEquipped : boolean
}

class ItemDTO {
  -itemId : int
  -itemName : String
  -itemType : ItemType
  -itemPriceBuy : int
  -itemPriceSell : int
  -itemEffectHp : int
  -itemEffectMp : int
  -itemAtkBonus : int
  -itemDefBonus : int
  -itemGrade : ItemGrade
}

class ShopView {
  +shopMenu()
}

class ShopController {
  +buyItem()
  +sellItem()
}

class ShopService {
  +showShopItems()
  +buyItem(int heroId, int itemId)
  +sellItem(int heroId, int itemId)
}

class ShopDAO {
  <<interface>>
  +selectShopItems() List~ItemDTO~
  +buyShopItem(int heroId, int itemId) void
  +sellShopItem(int heroId, int itemId) void
}

class ShopDTO {
  -shopId : int
  -fkItemId : int
}

InventoryView --> InventoryController
InventoryController --> InventoryService
InventoryService --> InventoryDAO

InventoryDAO --> InventoryDTO
InventoryDTO --> ItemDTO

ShopView --> ShopController
ShopController --> ShopService
ShopService --> ShopDAO

ShopDAO --> ShopDTO
ShopDTO --> ItemDTO

HeroDTO --> InventoryDTO
```

### 1.3 Battle + Monster + Skill + BattleResult

```mermaid
classDiagram

class BattleView {
  +battleMenu()
}

class BattleController {
  +startBattle()
  +attack()
  +useSkill()
}

class BattleService {
  +startBattle(int stage)
  +attack(HeroDTO hero, MonsterDTO monster)
  +useSkill(HeroDTO hero, MonsterDTO monster)
}

class MonsterDAO {
  <<interface>>
  +selectMonsters() List~MonsterDTO~
  +selectMonstersByStage(int stage) List~MonsterDTO~
}

class MonsterDTO {
  -monsterId : int
  -monsterName : String
  -monsterStage : int
  -monsterHp : int
  -monsterAttack : int
  -monsterDefense : int
  -monsterRewardExp : int
  -monsterRewardGem : int
  -fkSkillId : int
  -monsterSkillProb : int
}

class SkillDTO {
  -skillId : int
  -skillName : String
  -skillDamage : int
  -skillMpCost : int
  -skillMaxLevel : int
  -skillRequiredHeroLevel : int
  -skillUpgradeCost : int
}

class HeroSkillDTO {
  -fkHeroId : int
  -fkSkillId : int
  -skillLevel : int
}

class BattleResult {
  <<enumeration>>
  WIN
  LOSE
  ESCAPE
}

BattleView --> BattleController
BattleController --> BattleService

BattleService --> MonsterDAO
MonsterDAO --> MonsterDTO

MonsterDTO --> SkillDTO
HeroDTO --> HeroSkillDTO
HeroSkillDTO --> SkillDTO

BattleService --> BattleResult
```

### 1.4 Quest + enum

```mermaid
classDiagram

class QuestView {
  +questMenu()
}

class QuestController {
  +showQuest()
  +updateQuest()
}

class QuestService {
  +loadQuests(int heroId)
  +updateQuestProgress(QuestIngDTO questIng)
}

class QuestDAO {
  <<interface>>
  +selectQuestsByHeroId(int heroId) List~QuestDTO~
  +selectQuestById(int questId) QuestDTO
  +selectQuestIng(int heroId, int questId) QuestIngDTO
  +updateQuestProgress(QuestIngDTO questIng) void
}

class QuestDTO {
  -questId : int
  -questName : String
  -questInfo : String
  -questTarget : int
  -questType : QuestType
}

class QuestIngDTO {
  -fkHeroId : int
  -fkQuestId : int
  -questIngComplete : boolean
  -questIngProgress : int
}

class QuestType {
  <<enumeration>>
  HUNT
  CLEAR
  COLLECT
}

class ItemType {
  <<enumeration>>
  WEAPON
  ARMOR
  POTION
}

class ItemGrade {
  <<enumeration>>
  NORMAL
  RARE
  EPIC
}

QuestView --> QuestController
QuestController --> QuestService
QuestService --> QuestDAO

QuestDAO --> QuestDTO
QuestDAO --> QuestIngDTO

QuestIngDTO --> QuestDTO
QuestDTO --> QuestType

ItemDTO --> ItemType
ItemDTO --> ItemGrade

HeroDTO --> QuestIngDTO
```

## 2. DTO

### UserDTO

```java
int userId
String userLoginId
String userPwd
String userName
LocalDateTime userCreatedAt
```

### HeroDTO

```java
int heroId
int fkUserId
String heroName
int heroLevel
int heroExp
int heroHp
int heroMp
int heroAttack
int heroDefense
int heroGem
LocalDateTime heroCreatedAt
int heroMaxClearStage

List<InventoryDTO> inventoryList
List<HeroSkillDTO> skillList
```

### ItemDTO

```java
int itemId
String itemName
ItemType itemType
int itemPriceBuy
int itemPriceSell
int itemEffectHp
int itemEffectMp
int itemAtkBonus
int itemDefBonus
ItemGrade itemGrade
```

### ShopDTO

```java
int shopId
int fkItemId
ItemDTO item
```

### InventoryDTO

```java
int inventoryId
int fkHeroId
int fkItemId
int inventoryQuantity
boolean inventoryIsEquipped

ItemDTO item
```

### SkillDTO

```java
int skillId
String skillName
int skillDamage
int skillMpCost
int skillMaxLevel
int skillRequiredHeroLevel
int skillUpgradeCost
```

### HeroSkillDTO

```java
int fkHeroId
int fkSkillId
int skillLevel

SkillDTO skill
```

### MonsterDTO

```java
int monsterId
String monsterName
int monsterStage
int monsterHp
int monsterAttack
int monsterDefense
int monsterRewardExp
int monsterRewardGem
int fkSkillId
int monsterSkillProb

SkillDTO skill
```

### QuestDTO

```java
int questId
String questName
String questInfo
int questTarget
QuestType questType
```

### QuestIngDTO

```java
int fkHeroId
int fkQuestId
boolean questIngComplete
int questIngProgress

QuestDTO quest
```

## 3. DAO

### UserDAO

```java
UserDTO selectUser(String loginId)
int checkUserDuplication(String id)
void insertUser(UserDTO user)
```

### HeroDAO

```java
HeroDTO selectHeroByUserId(int userId)
int checkHeroDuplication(String heroName)

void insertHero(HeroDTO hero)
void resetHero(int heroId)

HeroDTO selectHeroById(int heroId)

List<HeroSkillDTO> selectHeroSkillsByHeroId(int heroId)
void upgradeHeroSkill(HeroSkillDTO heroSkill)

void updateClearStage(int heroId, int stage)
void updateHeroGem(int heroId, int gem)
```

### InventoryDAO

```java
List<InventoryDTO> selectInventoryByHeroId(int heroId)

void equipItem(int heroId, int itemId)
void unequipItem(int heroId, int itemId)

void updateUsedPotion(int heroId, int inventoryId)
void updateQuantity(int heroId, int itemId, int quantity)

void insertItem(int heroId, int itemId)
```

### MonsterDAO

```java
List<MonsterDTO> selectMonsters()
List<MonsterDTO> selectMonstersByStage(int stage)
```

### ShopDAO

```java
List<ItemDTO> selectShopItems()

void buyShopItem(int heroId, int itemId)
void sellShopItem(int heroId, int itemId)
```

### QuestDAO

```java
List<QuestDTO> selectQuestsByHeroId(int heroId)

QuestDTO selectQuestById(int questId)
QuestIngDTO selectQuestIng(int heroId, int questId)

void updateQuestProgress(QuestIngDTO questIng)
```

## 4. Service

### UserService

```java
UserDTO login(String loginId, String pwd)
void register(UserDTO user)
```

### HeroService

```java
HeroDTO createHero(HeroDTO hero)
HeroDTO loadHero(int userId)

HeroDTO getHeroInfo()
void levelUpCheck()
void upgradeSkill(HeroSkillDTO heroSkill)
void updateClearStage(int heroId, int stage)
```

### InventoryService

```java
void showInventory()
void equipItem(int itemId)
void unequipItem(int itemId)
void usePotion(int inventoryId)
```

### BattleService

```java
void startBattle(int stage)
void monsterAction(MonsterDTO monster)
void rewardProcess(MonsterDTO monster)
```

### ShopService

```java
void showShop()
void buyItem(int itemId)
void sellItem(int itemId)
```

### QuestService

```java
List<QuestDTO> showQuestList()
void updateProgress(QuestIngDTO questIng)
```

## 5. Controller

### UserController

```java
void login()
void register()
```

### HeroController

```java
void createHero()
void showHeroInfo()
void upgradeSkill()
```

### InventoryController

```java
void showInventory()
void equipItem()
void usePotion()
```

### BattleController

```java
void startBattle()
```

### ShopController

```java
void showShop()
void buyItem()
void sellItem()
```

### QuestController

```java
void showQuest()
```

## 6. View

### StartView

```java
void showStartMenu()
```

### UserView

```java
void loginView()
void registerView()
```

### HeroView

```java
void createHeroView()
void showHeroInfo()
void skillMenu()
```

### InventoryView

```java
void showInventory()
void equipMenu()
void potionMenu()
```

### BattleView

```java
void selectStage()
void showBattle()
```

### ShopView

```java
void showShop()
void buyMenu()
void sellMenu()
```

### QuestView

```java
void showQuestList()
void showQuestDetail()
```

## 7. Session

### LoginSession

```java
private static LoginSession instance

private HeroDTO currentHero
```

```java
public static LoginSession getInstance()

public HeroDTO getCurrentHero()
public void setCurrentHero(HeroDTO hero)

public void clear()
```
