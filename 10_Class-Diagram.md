# Class Diagram

```mermaid
classDiagram

%% =========================
%% MAIN ENTRY
%% =========================
class MainApp {
    +main(String[] args)
}

%% =========================
%% VIEW LAYER
%% =========================
class StartView
class LoginView
class MainView
class StageView
class BattleView
class HeroView
class SkillUpgradeView
class InventoryView
class ShopView
class QuestView
class StoryView
class FailView

%% =========================
%% CONTROLLER LAYER
%% =========================
class UserController {
    +login(String, String)
    +register(UserDTO)
}

class HeroController {
    +createHero(String)
    +deleteHero()
    +updateHero()
    +updateClearStage()
    +updateHeroGem()
}

class BattleController {
    +selectMonsterByStage(int)
    +createBattleHero()
    +attack(BattleHeroDTO, MonsterDTO)
    +monsterAttack(BattleHeroDTO, MonsterDTO)
    +defend(BattleHeroDTO)
    +useSkill(BattleHeroDTO, MonsterDTO, HeroSkillDTO)
    +useItem(BattleHeroDTO, BattlePotionDTO)
    +escape()
    +reward(MonsterDTO)
    +getHeroSkills()
    +defeatPenalty()
}

class InventoryController {
    +showInventory()
    +equipItem(int)
    +showPotionItems()
}

class ShopController {
    +showShop()
    +buyItem(int, int)
    +sellItem(int)
}

class QuestController {
    +selectQuestsByHeroId(int)
    +selectQuestById(int, int)
    +selectQuestIng(int)
    +selectQuestEnd(int)
    +updateQuestProgress(QuestDTO)
    +insertQuestInit(int)
}

class SkillController {
    +selectHeroSkills()
    +insertDefaultSkills()
    +upgradeHeroSkill(int)
    +deleteHeroSkills()
}

%% =========================
%% DTO LAYER
%% =========================
class UserDTO {
    -userId : int
    -loginId : String
    -userPassword : String
    -userName : String
}

class HeroDTO {
    -heroId : int
    -heroName : String
    -heroLevel : int
    -heroHp : int
    -heroMp : int
    -heroAttack : int
    -heroDefense : int
    -heroExp : int
    -heroGem : int
    -heroMaxClearStage : int
    +HeroDTO()
    +HeroDTO(...)
}

class BattleHeroDTO {
    -heroHp : int
    -heroMp : int
    -guardBonus : int
    -guardActive : boolean
    +setGuardBonus(int)
    +setGuardActive(boolean)
    +clearGuard()
    +isGuardActive()
}

class BattleActionResultDTO {
    -battleResult : BattleResult
    -resultValue : int
    -dice : int
    -skillName : String
    -potionName : String
    -potionType : String
    -action : BattleActionType
    +BattleActionResultDTO(...)
    +BattleActionResultDTO(...)
    +BattleActionResultDTO(...)
}

class SkillDTO {
    -skillId : int
    -skillName : String
    -skillDamage : int
    -skillMpCost : int
    -skillUpgradeCost : int
}

class HeroSkillDTO {
    -heroId : int
    -skill : SkillDTO
    -skillLevel : int
    +getCalculatedDamage()
    +getCalculatedMpCost()
    +getUpgradeCost()
}

class ItemDTO {
    -itemId : int
    -itemName : String
    -itemType : String
    -itemPriceBuy : int
    -itemPriceSell : int
}

class InventoryDTO {
    -inventoryId : int
    -inventoryQuantity : int
    -inventoryIsEquipped : int
    -item : ItemDTO
}

class BattlePotionDTO {
    -itemId : int
    -itemName : String
    -effectHp : int
    -effectMp : int
}

class MonsterDTO {
    -monsterId : int
    -monsterName : String
    -monsterHp : int
    -monsterAttack : int
    -monsterDefense : int
    -monsterSkillProb : int
    -monsterSkillInfo : SkillDTO
}

class QuestDTO {
    -questId : int
    -questName : String
    -questType : String
    -questInfo : String
    -questIngProgress : int
    -questTarget : int
    -heroId : int
}

%% =========================
%% SESSION / EXCEPTION
%% =========================
class LoginSession {
    -currentUser : UserDTO
    -currentHero : HeroDTO
    +getInstance()
    +setCurrentUser(UserDTO)
    +setCurrentHero(HeroDTO)
    +clear()
    +clearHero()
    +isLogin()
}

class GameException
class DuplicationException
class LoginFailException

%% =========================
%% ENUM
%% =========================
class BattleActionType {
    <<enumeration>>
    HERO_ATTACK
    HERO_SKILL
    HERO_ITEM
    MONSTER_ATTACK
    MONSTER_SKILL
    DEFEND
    ESCAPE
}

class BattleResult {
    <<enumeration>>
    CONTINUE
    WIN
    LOSE
    ESCAPE
    INVALID_ACTION
}

class RewardResult {
    <<enumeration>>
    REWARD
    LEVEL_UP
    MAX_LEVEL
    QUEST_PROGRESS
}

%% =========================
%% MAIN FLOW
%% =========================
MainApp --> LoginView
MainApp --> MainView
MainApp --> ShopView
MainApp --> InventoryView
MainApp --> HeroView
MainApp --> QuestView
MainApp --> StageView

%% =========================
%% VIEW → CONTROLLER
%% =========================
LoginView --> UserController
LoginView --> HeroController
HeroView --> SkillController
SkillUpgradeView --> SkillController
InventoryView --> InventoryController
ShopView --> ShopController
ShopView --> InventoryController
QuestView --> QuestController
BattleView --> BattleController
StageView --> BattleController

%% =========================
%% CONTROLLER → DTO
%% =========================
UserController --> UserDTO
HeroController --> HeroDTO
BattleController --> BattleHeroDTO
BattleController --> BattleActionResultDTO
BattleController --> MonsterDTO
BattleController --> HeroSkillDTO
BattleController --> BattlePotionDTO
InventoryController --> InventoryDTO
InventoryController --> BattlePotionDTO
ShopController --> ItemDTO
QuestController --> QuestDTO
SkillController --> HeroSkillDTO

%% =========================
%% DTO RELATION
%% =========================
BattleHeroDTO --|> HeroDTO
HeroSkillDTO --> SkillDTO
InventoryDTO --> ItemDTO
MonsterDTO --> SkillDTO

%% =========================
%% SESSION RELATION
%% =========================
LoginSession --> UserDTO
LoginSession --> HeroDTO

%% =========================
%% EXCEPTION RELATION
%% =========================
DuplicationException --|> GameException
LoginFailException --|> GameException

%% =========================
%% ENUM RELATION
%% =========================
BattleActionResultDTO --> BattleActionType
BattleActionResultDTO --> BattleResult
BattleController --> RewardResult
```
