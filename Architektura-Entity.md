# Dokumentace Entitní Architektury

## Přehled

Systém entit v projektu **UltimatniHra** následuje komponentový architektonický vzor.  Entity jsou herní objekty, které se mohou pohybovat, interagovat, vykreslovat a reagovat na události.  Systém je postaven kolem rozhraní (`IEntity`) s několika specializovanými komponentami, které zpracovávají různé aspekty chování entit.

## Obsah

- [Základní Architektura](#základní-architektura)
- [Komponenty Entit](#komponenty-entit)
  - [EntityRenderingComponent](#1-entityrenderingcomponent)
  - [EntityCollisionComponent](#2-entitycollisioncomponent)
  - [EntityLogicComponent](#3-entitylogiccomponent)
  - [EntityHealthComponent](#4-entityhealthcomponent)
  - [EntityInventoryComponent](#5-entityinventorycomponent)
- [Konkrétní Entita:  Hráč](#konkrétní-entita-hráč)
- [Integrace se Sprite Systémem](#integrace-se-sprite-systémem)
- [Integrace se Serverem](#integrace-se-serverem)
- [Příklady Použití](#příklady-použití)
- [Vývojové Diagramy](#vývojové-diagramy)
- [Bezpečnost Vláken](#poznámky-k-bezpečnosti-vláken)
- [Budoucí Vylepšení](#budoucí-vylepšení)

---

## Základní Architektura

### Rozhraní Entity (`IEntity`)

Základní rozhraní, které musí implementovat všechny entity.  Nachází se v `include/Entities/Entity.h`.

**Klíčové odpovědnosti:**
- Definovat kontrakt pro všechny typy entit
- Poskytnout přístup ke komponentám entity
- Zpracovat metody životního cyklu (Tick, Render)

```cpp
class IEntity {
public:
    // Životní cyklus
    virtual void Tick() = 0;
    virtual void Render(SDL_Renderer& windowRenderer, 
                       SDL_FRect& cameraRectangle, 
                       std::unordered_map<std::string, SDL_Texture*>& textures) = 0;

    // Akce entity
    virtual void Move(float dX, float dY) = 0;
    virtual void HandleTask(TaskData data) = 0;

    // Přístup ke komponentům
    virtual EntityCollisionComponent* GetCollisionComponent() = 0;
    virtual EntityLogicComponent* GetLogicComponent() = 0;
    virtual EntityHealthComponent* GetHealthComponent() = 0;
    virtual EntityRenderingComponent* GetRenderingComponent() = 0;
    virtual EntityInventoryComponent* GetInventoryComponent() = 0;

    // Přístup k serveru
    virtual Server* GetServer() const = 0;
};
```

---

## Komponenty Entit

### 1. EntityRenderingComponent

**Účel:** Zpracovává veškerou vizuální reprezentaci a správu sprite pro entity.

**Umístění:** `include/Entities/Entity.h` (řádky 79-97)

#### Klíčové Funkce
- Spravuje vykreslování sprite pomocí rozhraní `ISprite`
- Zpracovává stav animace (`AnimationType`)
- Ovládá směrové sprite podle úhlu entity
- Zpracovává aktualizace sprite snímek po snímku

#### Veřejné Metody

| Metoda | Parametry | Popis |
|--------|-----------|-------|
| `Render()` | `const SDL_Renderer*, const Coordinates&, const SDL_FRect&, std::unordered_map<std::string, SDL_Texture*>` | Vykreslí sprite entity na obrazovku |
| `Tick()` | `float deltaTime` | Aktualizuje animace sprite |
| `SetDirectionBaseOnAngle()` | `int angle` | Nastaví směr sprite podle úhlu entity (0-360°) |
| `SetAnimation()` | `AnimationType` | Změní aktuální animaci (IDLE, RUNNING, ATTACK, atd.) |
| `SetSprite()` | `std::unique_ptr<ISprite>` | Nahradí sprite entity |

#### Datové Členy
- `_sprite` - Unikátní ukazatel na implementaci ISprite
- `_rect` - SDL obdélník pro pozicování vykreslování

#### Mapování Směrů

| Rozsah Úhlu | Směr |
|-------------|------|
| 0° - 44° nebo 316° - 360° | DOLŮ (DOWN) |
| 45° - 135° | VPRAVO (RIGHT) |
| 136° - 224° | NAHORU (UP) |
| 225° - 315° | VLEVO (LEFT) |

#### Příklad Použití

```cpp
EntityRenderingComponent renderer(std::make_unique<PlayerSprite>());
renderer.SetAnimation(AnimationType::RUNNING);
renderer.SetDirectionBaseOnAngle(90); // Nastaví směr na VPRAVO
renderer. Tick(deltaTime);
renderer. Render(sdlRenderer, entityCoords, cameraRect, texturePool);
```

---

### 2. EntityCollisionComponent

**Účel:** Spravuje detekci kolizí a výpočty hitboxu. 

**Umístění:** `include/Entities/Entity.h` (řádky 99-129)

#### Klíčové Funkce
- Systém hitboxu se 4 body (kolize založená na rozích)
- Integrace s mapou kolizí světa
- Volitelný příznak pro vypnutí kolizí

#### Datové Struktury

```cpp
struct HitboxData {
    Coordinates corners[4];  // LEVÝ_HORNÍ, PRAVÝ_HORNÍ, PRAVÝ_DOLNÍ, LEVÝ_DOLNÍ
    bool disableCollision;
    bool colliding;
};
```

#### Veřejné Metody

| Metoda | Parametry | Vrací | Popis |
|--------|-----------|-------|-------|
| `CheckCollision()` | `float newX, float newY, const Server*` | `bool` | Testuje kolizi na navrhované pozici |
| `CheckCollisionAt()` | `float newX, float newY, const Server*` | `bool` | Kontrola kolize pouze pro čtení |
| `SetHitbox()` | `const HitboxData&` | `void` | Aktualizuje geometrii hitboxu |
| `DisableCollision()` | `bool` | `void` | Přepíná detekci kolizí |
| `GetHitbox()` | - | `HitboxData*` | Vrací ukazatel na data hitboxu |
| `GetCollisionStatus()` | - | `CollisionStatus` | Vrací aktuální stav kolize |

#### Algoritmus Kolize

1.  Vyhodnotí všechny 4 rohy hitboxu
2. Převede každý roh na souřadnice dlaždice (mřížka 32x32)
3. Kontroluje proti mapě kolizí světa přes Server
4. Vrací `true`, pokud JAKÝKOLIV roh koliduje
5. Aktualizuje příznak `_hitbox. colliding`

#### Příklad Nastavení Hitboxu

```cpp
EntityCollisionComponent:: HitboxData playerHitbox = {
    {
        {32, 32},   // LEVÝ_HORNÍ
        {64, 32},   // PRAVÝ_HORNÍ
        {64, 65},   // PRAVÝ_DOLNÍ
        {32, 65}    // LEVÝ_DOLNÍ
    },
    false,  // disableCollision
    false   // colliding
};
collisionComponent.SetHitbox(playerHitbox);
```

---

### 3. EntityLogicComponent

**Účel:** Základní AI a behaviorální systém - zpracovává pohyb, úkoly, události a skriptování.

**Umístění:** `include/Entities/Entity.h` (řádky 131-187)

#### Klíčové Funkce
- Systém fronty úkolů se sledováním stavu
- Fronta událostí pro zpracování akcí
- Systém vazby skriptů pro vlastní chování
- Výpočet pohybu s integrací kolizí
- Podpora hledání cesty

#### Datové Členy

| Člen | Typ | Popis |
|------|-----|-------|
| `_coordinates` | `Coordinates` | Pozice entity ve světě |
| `_tasks` | `std::vector<TaskData>` | Fronta čekajících úkolů |
| `_events` | `std::vector<EventData>` | Fronta událostí ke zpracování |
| `_scriptBindings` | `std::unordered_map<std::string, ScriptData>` | Připojené vlastní skripty |
| `_angle` | `int` | Směr otočení entity (stupně) |
| `_speed` | `float` | Rychlost pohybu (jednotky za sekundu) |
| `threshold` | `static constexpr float` | Prah vzdálenosti (1.0f) |

#### Systém Úkolů

```cpp
struct TaskData {
    enum class Status {
        PENDING,      // Ještě nezačal
        IN_PROGRESS,  // Právě se provádí
        DONE,         // Úspěšně dokončen
        FAILED        // Nepodařilo se dokončit
    };

    std::string taskName;
    
    // Data specifická pro úkol
    union {
        struct { float targetX, targetY; } moveTo;
        struct { int resourceId, amount; } gather;
        struct { int structureId; float x, y; } build;
    };
    
    std::vector<Coordinates> pathPoints;  // Pro hledání cesty
    Status status;
};
```

**Podporované Typy Úkolů:**
- `moveTo` - Přesun na cílové souřadnice
- `gather` - Sbírání zdrojů
- `build` - Stavba struktur

#### Systém Událostí

```cpp
enum class Event {
    MOVE,       // Příkaz pohybu
    ATTACK,     // Útočná akce
    PLACE,      // Umístění struktury
    INTERACT,   // Interakce s objektem
    INVENTORY,  // Správa inventáře
    DAMAGE,     // Utrpění poškození
    HEAL        // Obnovení zdraví
};

struct EventData {
    Event type;
    float dt;  // Delta čas pro zpracování
    
    union {
        struct { float dX, dY; } move;
        struct { int resourceId, amount; } gather;
        struct { int structureId; float x, y; } build;
        struct { int attackType; } attack;
        struct { float amount; } healthChange;
    } data;
};
```

#### Veřejné Metody

| Metoda | Parametry | Popis |
|--------|-----------|-------|
| `Move()` | `float dt, float dX, float dY, EntityCollisionComponent&, const Server*` | Zpracovává pohyb s kolizemi |
| `Tick()` | `float dt, const Server*, EntityCollisionComponent&, IEntity*` | Hlavní aktualizační smyčka |
| `AddEvent()` | `const EventData&` | Přidá událost do fronty |
| `BindScript()` | `const std::string&, const ScriptData&` | Připojí vlastní chování |
| `UnbindScript()` | `const std::string&` | Odebere vazbu skriptu |
| `GetBoundScript()` | `const std::string&` | Získá skript podle jména |
| `SetCoordinates()` | `const Coordinates&` | Nastaví pozici entity |
| `GetCoordinates()` | - | Získá pozici entity |
| `SetTasks()` | `const std::vector<TaskData>&` | Nahradí frontu úkolů |
| `SetTask()` | `const TaskData&` | Přidá úkol do fronty |
| `GetTasks()` | - | Získá všechny úkoly |
| `SetSpeed()` | `float` | Nastaví rychlost pohybu |
| `GetSpeed()` | - | Získá rychlost pohybu |
| `SetAngle()` | `int` | Nastaví směr otočení |
| `GetAngle()` | - | Získá směr otočení |

#### Systém Vazby Skriptů

```cpp
struct ScriptData {
    std::string scriptName;
    std::function<void(IEntity*, TaskData*)> function;
};
```

**Použití:**
```cpp
// Definování vlastního skriptu
EntityLogicComponent::ScriptData harvestScript;
harvestScript.scriptName = "harvest_tree";
harvestScript.function = [](IEntity* entity, TaskData* task) {
    // Vlastní logika sklizně
    task->status = TaskData::Status::DONE;
};

// Připojení skriptu k entitě
logicComponent.BindScript("harvest_tree", harvestScript);
```

#### Privátní Metody

| Metoda | Popis |
|--------|-------|
| `HandleEvent()` | Zpracovává jednu událost z fronty |
| `HandleTask()` | Provádí aktuální úkol |
| `ProcessNewTask()` | Inicializuje nový úkol (např. hledání cesty) |
| `SetAngleBasedOnMovement()` | Automaticky vypočítá směr otočení z vektoru pohybu |

---

### 4. EntityHealthComponent

**Účel:** Spravuje zdraví entity, poškození a stav smrti.

**Umístění:** `include/Entities/Entity.h` (řádky 189-209)

#### Datové Členy
- `health` - Aktuální body zdraví
- `maxHealth` - Maximální kapacita zdraví

#### Veřejné Metody

| Metoda | Parametry | Vrací | Popis |
|--------|-----------|-------|-------|
| `TakeDamage()` | `float damage` | `void` | Snižuje zdraví |
| `Heal()` | `float amount` | `void` | Obnovuje zdraví (omezeno na maxHealth) |
| `SetHealth()` | `float` | `void` | Přímý setter zdraví |
| `SetMaxHealth()` | `float` | `void` | Nastaví maximální zdraví |
| `GetHealth()` | - | `float` | Získá aktuální zdraví |
| `GetMaxHealth()` | - | `float` | Získá maximální zdraví |
| `isDead()` | - | `bool` | Vrací true, pokud zdraví <= 0 |

#### Příklad Použití

```cpp
EntityHealthComponent health(100.0f, 100.0f);  // health, maxHealth

// Utrpění poškození
health. TakeDamage(25.0f);  // health = 75.0f

// Léčení
health.Heal(50.0f);  // health = 100.0f (omezeno na maxHealth)

// Kontrola smrti
if (health.isDead()) {
    // Zpracování smrti entity
}
```

---

### 5. EntityInventoryComponent

**Účel:** Správa předmětů a zdrojů (momentálně základní implementace).

**Umístění:** `include/Entities/Entity.h` (řádky 211-215)

#### Status
⚠️ **K implementaci**

#### Plánované Funkce
- Ukládání předmětů
- Správa zdrojů
- Integrace UI inventáře

---

## Konkrétní Entita:  Hráč

**Umístění:** `include/Entities/Player.hpp`

Třída `Player` je hlavní entita ovládaná hráčem implementující `IEntity`.

### Složení Komponent

```cpp
class Player final : public IEntity {
private:
    EntityRenderingComponent _entityRenderingComponent;
    EntityCollisionComponent _entityCollisionComponent;
    EntityLogicComponent _entityLogicComponent;
    EntityHealthComponent _entityHealthComponent;
    EntityInventoryComponent _entityInventoryComponent;
    
    Server* _server;

public:
    // Implementace IEntity
    void Tick() override;
    void Render(... ) override;
    void Move(float dX, float dY) override;
    void HandleTask(TaskData data) override;
    
    // Statické tovární metody
    static void Create(Server* server);
    static void Load(Server* server);
    
    // Konstruktor
    Player(Server* server, const Coordinates& coordinates);
};
```

### Detaily Konstruktoru

```cpp
Player::Player(Server* server, const Coordinates& coordinates):
    _entityRenderingComponent(std::make_unique<PlayerSprite>()),
    _entityCollisionComponent(EntityCollisionComponent:: HitboxData{}),
    _entityLogicComponent(coordinates),
    _entityHealthComponent(100.0f, 100.0f) 
{
    _server = server;
    
    // Nastavení hitboxu (posun 32x32 v rámci sprite 96x96)
    EntityCollisionComponent::HitboxData playerHitboxData = {
        {
            {32, 32},  // LEVÝ_HORNÍ
            {64, 32},  // PRAVÝ_HORNÍ
            {64, 65},  // PRAVÝ_DOLNÍ
            {32, 65}   // LEVÝ_DOLNÍ
        },
        false,  // disableCollision
        false   // colliding
    };
    
    _entityLogicComponent.SetSpeed(200.0f);
    _entityRenderingComponent.SetAnimation(AnimationType::IDLE);
    _entityCollisionComponent.SetHitbox(playerHitboxData);
}
```

### Funkce Specifické pro Hráče

- **Výchozí Rychlost:** 200 jednotek/sekundu
- **Výchozí Zdraví:** 100 HP
- **Sprite:** PlayerSprite (96x96px, 8 snímků, směrový)
- **Hitbox:** Oblast 32x32 v rámci hranic sprite
- **Počáteční Animace:** IDLE

---

## Integrace se Sprite Systémem

Entity používají rozhraní **ISprite** pro vykreslování.  Sprite systém poskytuje snímkovou animaci, směrové sprite a správu textur.

### Rozhraní Sprite

```cpp
class ISprite {
public:
    virtual ~ISprite() = default;

    // Aktualizace animace sprite
    virtual void Tick(float deltaTime) = 0;

    // Settery
    virtual void setDirection(Direction newDirection) = 0;
    virtual void setAnimation(AnimationType newAnimation) = 0;

    // Gettery
    virtual std::tuple<std::string, SDL_FRect*> getFrame() = 0;
    virtual int getWidth() const = 0;
    virtual int getHeight() const = 0;
};
```

### Typy Animací

```cpp
enum class AnimationType {
    NONE,
    IDLE,
    RUNNING,
    ATTACK1,
    ATTACK2,
    INTERACT,
    DYING
};
```

### Typy Směrů

```cpp
enum class Direction {
    OMNI,   // Všesměrový (bez směru)
    UP,
    DOWN,
    LEFT,
    RIGHT
};
```

### Běžné Implementace Sprite

| Třída Sprite | Velikost | Snímky | Doba Snímku | Směr | Použití |
|--------------|----------|--------|-------------|------|---------|
| `PlayerSprite` | 96x96 | 8 | 0.1s | Směrový | Postava hráče |
| `TreeSprite` | 96x64 | 16 | 0.2s | Všesměrový | Stromové struktury |

### Příklad Nastavení Sprite

```cpp
// PlayerSprite.hpp
class PlayerSprite : public ISprite {
    SpriteRenderingContext renderingContext = 
        SpriteRenderingContext(
            "player",           // Název textury
            Direction::DOWN,    // Počáteční směr
            0.1f,               // Doba snímku (10 FPS)
            8,                  // Počet snímků
            96, 96,             // Šířka, výška
            0.0f,               // Mezery mezi snímky
            0.0f                // Posun Y
        );
public:
    void Tick(float deltaTime) override;
    void setDirection(Direction newDirection) override;
    void setAnimation(AnimationType newAnimation) override;
    std::tuple<std::string, SDL_FRect*> getFrame() override;
    int getWidth() const override;
    int getHeight() const override;
};
```

### Konvence Pojmenování Textur

Sprite systém konstruuje názvy textur podle následujícího vzoru:
```
{textureName}_{animation}_{direction}_{frameNumber}
```

**Příklad:**
- `player_RUNNING_DOWN_1`
- `player_IDLE_UP_3`
- `tree_1` (všesměrový, bez animace)

---

## Integrace se Serverem

Všechny entity udržují ukazatel na třídu `Server`, která poskytuje centralizovanou správu herního stavu.

### Odpovědnosti Serveru

| Funkce | Popis |
|--------|-------|
| **Delta Čas** | Hodnoty času nezávislé na snímcích pro plynulý pohyb |
| **Mapa Kolizí** | Data kolizí světa (mřížka 32x32 dlaždic) |
| **Správa Entit** | Bezpečné ukládání entit/hráčů vůči vláknům |
| **Správa Struktur** | Sledování budov a struktur |
| **Data Světa** | Seed, bod spawnu, generování světa |

### Metody Serveru Používané Entitami

```cpp
class Server {
public:
    // Čas
    float getDeltaTime();
    float getDeltaTime_unprotected() const;
    
    // Přístup k mapě kolizí
    int getMapValue(int x, int y, WorldData:: MapType mapType);
    int getMapValue_unprotected(int x, int y, WorldData::MapType mapType);
    void setMapValue(int x, int y, WorldData::MapType mapType, int value);
    
    // Přístup k entitám
    std::shared_ptr<IEntity> getEntity(int entityId);
    std::shared_ptr<IEntity> getPlayer(int playerId);
    Coordinates getPlayerPos(int playerId);
    
    // Modifikace entit
    void setEntityPos(int entityId, Coordinates newCoordinates);
    void setEntityCollision(int entityId, bool disable);
};
```

### Bezpečnost Vláken

Server používá `std::shared_mutex` pro bezpečný přístup z vláken: 
- **Operace čtení:** Více vláken může číst současně
- **Operace zápisu:** Vyžadován exkluzivní zámek
- **Nechráněné metody:** Používány, když je zámek již držen

---

## Příklady Použití

### Vytvoření a Inicializace Entity

```cpp
#include "Entities/Player.hpp"
#include "Server/Server.h"

// Vytvoření serveru
auto server = std::make_shared<Server>();
server->setSeed(12345);

// Vytvoření hráče na bodu spawnu
Coordinates spawnPoint = {4000. 0f, 4000.0f};
auto player = std::make_shared<Player>(server. get(), spawnPoint);

// Konfigurace hráče
player->SetSpeed(250.0f);
player->GetHealthComponent()->SetMaxHealth(150.0f);
player->GetHealthComponent()->SetHealth(150.0f);
```

### Nastavení Úkolů

```cpp
// Vytvoření úkolu pohybu
TaskData moveTask;
moveTask.taskName = "moveTo";
moveTask.moveTo. targetX = 5000.0f;
moveTask.moveTo.targetY = 5000.0f;
moveTask.status = TaskData::Status::PENDING;

// Přidání úkolu hráči
player->SetTask(0);

// Vytvoření úkolu sbírání
TaskData gatherTask;
gatherTask. taskName = "gather";
gatherTask.gather.resourceId = 1;  // Dřevo
gatherTask.gather.amount = 10;
gatherTask.status = TaskData::Status::PENDING;

player->GetLogicComponent()->SetTask(gatherTask);
```

### Zpracování Událostí

```cpp
// Událost poškození
EventData damageEvent;
damageEvent. type = Event:: DAMAGE;
damageEvent.dt = server->getDeltaTime();
damageEvent.data.healthChange.amount = 25.0f;
player->AddEvent(damageEvent);

// Událost pohybu
EventData moveEvent;
moveEvent.type = Event:: MOVE;
moveEvent.dt = server->getDeltaTime();
moveEvent.data.move.dX = 1.0f;
moveEvent. data.move.dY = 0.0f;
player->AddEvent(moveEvent);

// Událost útoku
EventData attackEvent;
attackEvent.type = Event:: ATTACK;
attackEvent.dt = server->getDeltaTime();
attackEvent.data.attack.attackType = 1;  // Na blízko
player->AddEvent(attackEvent);
```

### Integrace do Herní Smyčky

```cpp
// Hlavní herní smyčka
while (gameRunning) {
    float deltaTime = calculateDeltaTime();
    server->setDeltaTime(deltaTime);
    
    // Aktualizace všech entit
    for (auto& [id, entity] : server->getEntities()) {
        entity->Tick();
    }
    
    // Vykreslení všech entit
    SDL_RenderClear(renderer);
    for (auto& [id, entity] : server->getEntities()) {
        entity->Render(renderer, cameraRect, texturePool);
    }
    SDL_RenderPresent(renderer);
}
```

### Vlastní Vazba Skriptu

```cpp
// Definování vlastního skriptu sklizně
EntityLogicComponent::ScriptData harvestScript;
harvestScript. scriptName = "harvest_tree";
harvestScript.function = [](IEntity* entity, TaskData* task) {
    // Získání stromu na cílové pozici
    float targetX = task->build.x;
    float targetY = task->build.y;
    
    // Kontrola, zda je entita dostatečně blízko
    Coordinates entityPos = entity->GetCoordinates();
    float distance = sqrt(pow(targetX - entityPos.x, 2) + 
                         pow(targetY - entityPos. y, 2));
    
    if (distance < 50.0f) {
        // Sklizeň stromu
        // Přidání dřeva do inventáře (až bude implementováno)
        task->status = TaskData::Status:: DONE;
    } else {
        // Přiblížení se
        task->status = TaskData:: Status::IN_PROGRESS;
    }
};

// Připojení skriptu k entitě
player->GetLogicComponent()->BindScript("harvest_tree", harvestScript);

// Vytvoření úkolu používajícího skript
TaskData harvestTask;
harvestTask. taskName = "harvest_tree";
harvestTask.build.x = 4500.0f;
harvestTask.build.y = 4200.0f;
harvestTask.status = TaskData::Status:: PENDING;
player->GetLogicComponent()->SetTask(harvestTask);
```

### Detekce Kolizí

```cpp
// Kontrola, zda je pohyb platný
float proposedDX = 10.0f;
float proposedDY = 0.0f;

auto* collisionComp = player->GetCollisionComponent();
bool wouldCollide = collisionComp->CheckCollisionAt(
    proposedDX, 
    proposedDY, 
    server. get()
);

if (!wouldCollide) {
    player->Move(proposedDX, proposedDY);
} else {
    // Zpracování kolize (např. sklouznutí podél zdi)
}
```

---

## Vývojové Diagramy

### Tok Zpracování Událostí

```
Vstup Uživatele / Herní Logika
         ↓
   Vytvoření EventData
         ↓
   AddEvent() do fronty
         ↓
   Entity:: Tick() zavoláno
         ↓
   EntityLogicComponent::Tick()
         ↓
   HandleEvent() pro každou událost ve frontě
         ↓
   ┌─────────────┴─────────────┐
   ↓                           ↓
Zpracování Události      Vytvoření Úkolů
   ↓                           ↓
Aktualizace Komponent    Přidání do Fronty Úkolů
   ↓                           ↓
Modifikace Animace       Nastavení Stavu:  PENDING
   ↓                           ↓
Modifikace Zdraví        ProcessNewTask()
   ↓                           ↓
Vykreslení Změn          Stav: IN_PROGRESS
```

### Tok Zpracování Úkolů

```
Úkol Vytvořen (Stav: PENDING)
         ↓
   Přidán do fronty _tasks
         ↓
   Entity::Tick() zavoláno
         ↓
   EntityLogicComponent::Tick()
         ↓
   ProcessNewTask() pokud PENDING
         ↓
   ┌─────────────┴─────────────┐
   ↓                           ↓
Inicializace Úkolu      Výpočet Cesty (pokud pohyb)
   ↓                           ↓
Nastavení Stavu:  IN_PROGRESS   Uložení pathPoints
         ↓
   ┌─────────────┴─────────────┐
   ↓                           ↓
HandleTask() každý snímek   Provedení Logiky Úkolu
   ↓                           ↓
Aktualizace Pokroku        Kontrola Dokončení
   ↓                           ↓
   ┌─────────────┴─────────────┐
   ↓                           ↓
Stav: DONE              Stav: FAILED
   ↓                           ↓
Odebrání z fronty       Odebrání z fronty
```

### Pipeline Vykreslování

```
Window:: advanceFrame()
         ↓
   SDL_RenderClear()
         ↓
   Pro každou entitu na serveru
         ↓
   Entity::Render()
         ↓
   EntityRenderingComponent::Render()
         ↓
   Získání snímku sprite:  _sprite->getFrame()
         ↓
   Výpočet pozice na obrazovce (svět - kamera)
         ↓
   SDL_RenderTexture()
         ↓
   SDL_RenderPresent()
```

### Pipeline Detekce Kolizí

```
EntityLogicComponent::Move()
         ↓
   Výpočet nové pozice (x + dX, y + dY)
         ↓
   EntityCollisionComponent::CheckCollision()
         ↓
   Pro každý roh v hitboxu (4 rohy)
         ↓
   Převod světových souřadnic na souřadnice dlaždic
         ↓
   tileX = floor((corner.x + newX) / 32)
   tileY = floor((corner. y + newY) / 32)
         ↓
   Kontrola hranic (0 <= tile < MAPSIZE)
         ↓
   Server::getMapValue_unprotected(tileX, tileY)
         ↓
   ┌─────────────┴─────────────┐
   ↓                           ↓
Hodnota == 0            Hodnota != 0
(Žádná kolize)          (Kolize detekována)
   ↓                           ↓
Pokračování kontroly    Nastavení _hitbox. colliding = true
   ↓                           ↓
Všechny rohy volné      Vrácení true
   ↓
Vrácení false
   ↓
Aplikování pohybu NEBO zamítnutí pohybu
```

---

## Poznámky k Bezpečnosti Vláken

### Zamykání na Úrovni Serveru

Třída `Server` používá `std::shared_mutex serverMutex` pro bezpečný přístup z vláken: 

```cpp
class Server {
    std::shared_mutex serverMutex;
    
    // Bezpečné metody (získávají zámek)
    void setDeltaTime(float dt) {
        std::unique_lock lock(serverMutex);
        _deltaTime = dt;
    }
    
    float getDeltaTime() {
        std::shared_lock lock(serverMutex);
        return _deltaTime;
    }
    
    // Nechráněné metody (předpokládají držený zámek)
    float getDeltaTime_unprotected() const {
        return _deltaTime;
    }
};
```

### Nejlepší Postupy

1. **Používejte nechráněné metody, když je zámek již držen:**
   ```cpp
   // DOBŘE: Zamknout jednou, použít vícekrát
   {
       std::shared_lock lock(serverMutex);
       float dt = getDeltaTime_unprotected();
       int value = getMapValue_unprotected(x, y, mapType);
   }
   
   // ŠPATNĚ: Více zámků (pomalejší)
   float dt = getDeltaTime();
   int value = getMapValue(x, y, mapType);
   ```

2. **Upřednostňujte sdílené zámky pro operace čtení:**
   ```cpp
   std::shared_lock lock(serverMutex);  // Více čtenářů povoleno
   ```

3. **Používejte unikátní zámky pro operace zápisu:**
   ```cpp
   std::unique_lock lock(serverMutex);  // Exkluzivní přístup
   ```

### Bezpečnost Komponent Entity vůči Vláknům

- **EntityRenderingComponent:** Obvykle přístup pouze z hlavního vlákna
- **EntityCollisionComponent:** Přístup pouze pro čtení z více vláken je bezpečný
- **EntityLogicComponent:** Úkoly/události by měly být modifikovány z jednoho vlákna
- **EntityHealthComponent:** Používejte atomické operace při přístupu z více vláken

---

## Budoucí Vylepšení

Na základě komentářů v kódu a architektury: 

### Plánované Funkce

#### 1. Systém Dispečinku Příkazů
```cpp
// Z komentáře Entity. h: 
// Vytvorit command dispatch thread pro entity, struktury atd.
// access pres konzoli ingame
```
- Vyhrazené vlákno pro zpracování příkazů entit
- Konzole ve hře pro manipulaci s entitami
- Ladění a ovládání v reálném čase

#### 2. Systém Inventáře
```cpp
class EntityInventoryComponent {
    // K implementaci
    std::vector<Item> items;
    int capacity;
    
    void AddItem(const Item& item);
    void RemoveItem(int itemId);
    Item* GetItem(int itemId);
    bool HasSpace() const;
};
```

#### 3. Další Typy Entit

**NPC (Neherní Postavy):**
```cpp
class NPC :  public IEntity {
    NPCBehavior behavior;
    DialogueTree dialogue;
    QuestData questGiver;
};
```

**Nepřátelé:**
```cpp
class Enemy : public IEntity {
    CombatStats stats;
    AIController ai;
    LootTable loot;
};
```

**Obchodníci:**
```cpp
class Merchant : public IEntity {
    Inventory shop;
    PriceList prices;
    Reputation reputation;
};
```

#### 4. Vylepšený Systém Úkolů

- **Priority úkolů:** Fronty s vysokou/střední/nízkou prioritou
- **Přerušení úkolů:** Možnost zrušení a nahrazení
- **Řetězení úkolů:** Automatické sekvence úkolů
- **Validace úkolů:** Validace před provedením

#### 5. Pokročilé Skriptování

- **Integrace Lua:** Externí soubory skriptů
- **Hot reloading:** Aktualizace skriptů bez restartu
- **Ladění skriptů:** Breakpointy a logování
- **Tržiště skriptů:** Chování sdílené komunitou

#### 6. Podpora Sítě

```cpp
// Synchronizace entit pro více hráčů
class NetworkedEntity : public IEntity {
    NetID networkId;
    void Serialize(NetworkPacket& packet);
    void Deserialize(const NetworkPacket& packet);
    void OnRemoteUpdate(const EntityState& state);
};
```

### Vylepšení Výkonu

1. **Prostorové dělení:** Quadtree pro dotazy na entity
2. **Pooling komponent:** Snížení alokací
3. **Multivláknové aktualizace:** Paralelní zpracování entit
4. **LOD systém:** Snížení aktualizací pro vzdálené entity

---

## Související Soubory

### Hlavní Soubory

| Soubor | Popis |
|--------|-------|
| [`include/Entities/Entity.h`](https://github.com/spl1x1/UltimatniHra/blob/master/include/Entities/Entity.h) | Rozhraní entity a definice komponent |
| [`src/Entities/Entity.cpp`](https://github.com/spl1x1/UltimatniHra/blob/master/src/Entities/Entity. cpp) | Implementace komponent |
| [`include/Entities/Player.hpp`](https://github.com/spl1x1/UltimatniHra/blob/master/include/Entities/Player.hpp) | Hlavička entity hráče |
| [`src/Entities/Player.cpp`](https://github.com/spl1x1/UltimatniHra/blob/master/src/Entities/Player.cpp) | Implementace entity hráče |

### Související Systémy

| Systém | Soubory |
|--------|---------|
| **Sprity** | `include/Sprites/Sprite.hpp`, `src/Sprites/Sprite.cpp` |
| **Server** | `include/Server/Server.h`, `src/Server/Server.cpp` |
| **Struktury** | `include/Structures/Structure.h`, `src/Structures/Structure.cpp` |
| **Hledání cesty** | `include/Server/BossPathfinding.h` |

### Vyhledávání

- [Vyhledat "entity" v repozitáři](https://github.com/spl1x1/UltimatniHra/search?q=entity&type=code)
- [Vyhledat "component" v repozitáři](https://github.com/spl1x1/UltimatniHra/search?q=component&type=code)
- [Vyhledat "IEntity" v repozitáři](https://github.com/spl1x1/UltimatniHra/search?q=IEntity&type=code)

---

## Příloha: Kompletní Kódová Reference

### Enum Event

```cpp
enum class Event {
    MOVE,       // Příkaz pohybu (dX, dY)
    ATTACK,     // Útočná akce (attackType)
    PLACE,      // Umístění struktury (structureId, x, y)
    INTERACT,   // Interakce s objektem (pozice)
    INVENTORY,  // Správa inventáře (items)
    DAMAGE,     // Utrpění poškození (amount)
    HEAL        // Obnovení zdraví (amount)
};
```

### Enum Status TaskData

```cpp
enum class Status {
    PENDING,      // Úkol vytvořen, ale nezačal
    IN_PROGRESS,  // Úkol se právě provádí
    DONE,         // Úkol úspěšně dokončen
    FAILED        // Úkol se nepodařilo dokončit
};
```

### Struktura CollisionStatus

```cpp
struct CollisionStatus {
    bool colliding;
    bool collisionDisabled;
};
```

### Struktura Coordinates

```cpp
struct Coordinates {
    float x;
    float y;
};
```

---

## Informace o Verzi

- **Projekt:** UltimatniHra
- **Repozitář:** [spl1x1/UltimatniHra](https://github.com/spl1x1/UltimatniHra)
- **Verze Dokumentace:** 1.0
- **Poslední Aktualizace:** 2025-12-28
- **Reference Commitu:** c98dc4341c4ab46f29a4ad772aaf255b14da4427

---

## Přispívání

Při přispívání kódu souvisejícího s entitami:

1. Dodržujte komponentovou architekturu
2. Udržujte bezpečnost vláken pro interakce se Serverem
3. Dokumentujte nové typy úkolů a události
4. Aktualizujte tuto dokumentaci s novými funkcemi
5. Přidávejte jednotkové testy pro nové komponenty

---

## Licence

Viz soubor LICENSE v repozitáři pro podrobnosti.

---

**Poznámka:** Některé detaily implementace mohou být v této dokumentaci neúplné kvůli omezením výsledků vyhledávání. Pro kompletní implementaci se prosím odkazujte na [zdrojový kód repozitáře](https://github.com/spl1x1/UltimatniHra).