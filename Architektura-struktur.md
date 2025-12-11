# Architektura struktur v projektu

## Přehled

Systém struktur je navržen pro správu herních objektů jako stromy, budovy a další statické entity ve hře. Architektura je založena na dědičnosti a komponentovém přístupu s thread-safe přístupem přes Server.

---

## Základní komponenty

### IStructure (Interface)

Abstraktní rozhraní definující základní chování všech struktur:

```cpp
class IStructure {
public:
    virtual ~IStructure() = 0;
    virtual structureType getType() const = 0;
    virtual int getId() const = 0;
    virtual void Tick(float deltaTime) = 0;
    virtual void render(SDL_Renderer& windowRenderer, SDL_FRect& cameraRectangle,
                       std::unordered_map<std::string, SDL_Texture*>& textures) const = 0;
};
```

**Metody:**
- `getType()` - Vrací typ struktury z enumu `structureType`
- `getId()` - Vrací unikátní ID struktury přidělené serverem
- `Tick(float deltaTime)` - Aktualizuje stav struktury (animace, logika)
- `render(...)` - Vykresluje strukturu na obrazovku

---

### StructureRenderingComponent

Komponenta zodpovědná za vykreslování struktury:

**Funkce:**
- Drží sprite struktury (`std::unique_ptr<ISprite>`)
- Cachuje pozice čtyř rohů pro optimalizaci culling
- Automaticky zarovnává strukturu na 32×32 grid
- Metoda `dismisCorners()` kontroluje, zda je struktura viditelná v kameře

**Klíčové metody:**
- `renderSprite(...)` - Vykreslí sprite, pokud je v zorném poli kamery
- `Tick(float deltaTime)` - Aktualizuje animaci sprite

---

### StructureHitbox

Komponenta pro kolizní systém:

**Funkce:**
- Ukládá body hitboxu relativně k levému hornímu rohu
- Automaticky zapisuje/maže body do collision mapy serveru
- Destruktor automaticky čistí collision mapu

**API metody:**
- `addPoint(x, y)` - Přidá jeden bod relativně k levému hornímu rohu
- `addRowOfPoints(x, y, length)` - Přidá vodorovnou řadu bodů
- `addColumnOfPoints(x, y, length)` - Přidá svislý sloupec bodů
- `finalize()` - Zapíše hitbox do collision mapy (volat v konstruktoru)
- `destroy()` - Vymaže hitbox z collision mapy (volat v destruktoru)

---

## Enum typů struktur

```cpp
enum class structureType {
    HOUSE,
    FARM,
    BARRACKS,
    TOWER,
    TREE
};
```

Přidávejte nové typy podle potřeby a nezapomeňte je registrovat v `Server::addStructure()`.

---

## Návod pro vytvoření nové struktury

### Krok 1: Vytvořte sprite třídu

Sprite musí implementovat `ISprite` interface:

```cpp
class MyStructureSprite : public ISprite {
public:
    std::tuple<std::string, SDL_FRect*> getFrame() override;
    int getWidth() override;
    int getHeight() override;
    void Tick(float deltaTime) override;
};
```

---

### Krok 2: Vytvořte hlavní třídu struktury

**Header soubor** (`MyStructure.h`):

```cpp
#ifndef MYSTRUCTURE_H
#define MYSTRUCTURE_H

#include "Structure.h"

class MyStructure : public IStructure {
    int _id;
    StructureRenderingComponent _renderingComponent;
    StructureHitbox _hitboxComponent;

public:
    // Interface implementation
    [[nodiscard]] structureType getType() const override;
    [[nodiscard]] int getId() const override;
    void Tick(float deltaTime) override;
    void render(SDL_Renderer& windowRenderer, SDL_FRect& cameraRectangle,
               std::unordered_map<std::string, SDL_Texture*>& textures) const override;

    // Constructor & Destructor
    MyStructure(int id, Coordinates topLeftCorner, const std::shared_ptr<Server>& server);
    ~MyStructure() override;
};

#endif
```

**Implementation soubor** (`MyStructure.cpp`):

```cpp
#include "MyStructure.h"
#include "MyStructureSprite.hpp"

structureType MyStructure::getType() const {
    return structureType::MYTYPE; // Přidejte MYTYPE do enumu
}

int MyStructure::getId() const {
    return _id;
}

void MyStructure::Tick(float deltaTime) {
    _renderingComponent.Tick(deltaTime);
}

void MyStructure::render(SDL_Renderer& windowRenderer, SDL_FRect& cameraRectangle,
                        std::unordered_map<std::string, SDL_Texture*>& textures) const {
    _renderingComponent.renderSprite(windowRenderer, cameraRectangle, textures);
}

MyStructure::MyStructure(int id, Coordinates topLeftCorner, const std::shared_ptr<Server>& server)
    : _id(id),
      _renderingComponent(std::make_unique<MyStructureSprite>(), topLeftCorner),
      _hitboxComponent(server, topLeftCorner) {

    // Definujte hitbox - příklad pro 3×2 strukturu
    _hitboxComponent.addPoint(0, 0);
    _hitboxComponent.addRowOfPoints(1, 0, 2); // 2 další bloky vodorovně
    _hitboxComponent.addColumnOfPoints(0, 1, 1); // 1 blok svisle

    _hitboxComponent.finalize();
}

MyStructure::~MyStructure() {
    _hitboxComponent.destroy();
}
```

---

### Krok 3: Registrace v serveru

V souboru `Server.cpp` přidejte do metody `addStructure()`:

```cpp
void Server::addStructure(Coordinates coordinates, structureType type) {
    std::lock_guard lock(serverMutex);
    int newId = getNextStructureId();

    switch (type) {
        case structureType::MYTYPE: {
            auto newStructure = std::make_shared<MyStructure>(newId, coordinates, getSharedPtr());
            _structures[newId] = newStructure;
            break;
        }
        // ... další typy ...
        default:
            break;
    }
}
```

---

### Krok 4: Vytvoření instance

V kódu vytvořte strukturu pomocí:

```cpp
server->addStructure({x, y}, structureType::MYTYPE);
```

---

## Příklad: Tree struktura

### Tree.h

```cpp
#ifndef TREE_H
#define TREE_H

#include "Structure.h"

class Tree: public IStructure {
    int _id;
    StructureRenderingComponent _renderingComponent;
    StructureHitbox _hitboxComponent;

public:
    [[nodiscard]] structureType getType() const override;
    [[nodiscard]] int getId() const override;
    void Tick(float deltaTime) override;
    void render(SDL_Renderer& windowRenderer, SDL_FRect& cameraRectangle,
               std::unordered_map<std::string, SDL_Texture*>& textures) const override;

    Tree(int id, Coordinates topLeftCorner, const std::shared_ptr<Server>& server);
    ~Tree() override;
};

#endif
```

### Tree.cpp

```cpp
#include "Tree.h"
#include "TreeSprite.hpp"

structureType Tree::getType() const {
    return structureType::TREE;
}

int Tree::getId() const {
    return _id;
}

void Tree::Tick(float deltaTime) {
    _renderingComponent.Tick(deltaTime);
}

void Tree::render(SDL_Renderer& windowRenderer, SDL_FRect& cameraRectangle,
                 std::unordered_map<std::string, SDL_Texture*>& textures) const {
    _renderingComponent.renderSprite(windowRenderer, cameraRectangle, textures);
}

Tree::Tree(int id, Coordinates topLeftCorner, const std::shared_ptr<Server>& server)
    : _id(id),
      _renderingComponent(std::make_unique<TreeSprite>(), topLeftCorner),
      _hitboxComponent(server, topLeftCorner) {

    _hitboxComponent.addPoint(1, 1); // Jediný kolizní bod
    _hitboxComponent.finalize();
}

Tree::~Tree() {
    _hitboxComponent.destroy();
}
```

---

## Technické poznámky

### Automatické zarovnání na grid

Obě komponenty (`StructureRenderingComponent` i `StructureHitbox`) automaticky zarovnávají `topLeftCorner` na 32×32 grid:

```cpp
Coordinates topLeft = {
    (std::floor(topLeftCorner.x / 32)) * 32,
    (std::floor(topLeftCorner.y / 32)) * 32
};
```

### Thread safety

- Server používá `std::shared_mutex` pro thread-safe přístup
- Všechny operace se strukturami jsou atomické
- Collision mapa je chráněna mutexem

### Optimalizace vykreslování

- `dismisCorners()` kontroluje všechny 4 rohy struktury
- Struktura se nevykresluje, pokud není viditelná v kameře
- Používá se frustum culling pro lepší výkon

---

## Životní cyklus struktury

1. **Vytvoření**: `server->addStructure(coords, type)`
2. **Registrace**: Server přidělí ID a uloží do `_structures` mapy
3. **Inicializace**: Konstruktor vytvoří komponenty a zapíše hitbox
4. **Update**: Každý frame se volá `Tick()` a `render()`
5. **Zničení**: Destruktor automaticky vyčistí hitbox z collision mapy

---

## Doporučené postupy

- ✅ Vždy volejte `finalize()` na konci konstruktoru
- ✅ Vždy volejte `destroy()` v destruktoru
- ✅ Používejte `std::make_unique` pro sprite
- ✅ Používejte `std::shared_ptr` pro Server reference
- ✅ Definujte hitbox relativně k levému hornímu rohu
- ❌ Nevytvářejte struktury mimo Server
- ❌ Nemodifikujte collision mapu ručně