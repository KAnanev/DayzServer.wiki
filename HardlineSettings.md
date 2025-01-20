## Finding HardlineSettings.json
The **HardlineSettings.json** file can be found in the following path:  
`mpmissions/dayzoffline.mapname/expansion/settings/`

---

## Setting Parameters:

### m_Version
**Тип:** Integer<ExpansionHardlineItemRarity>  
Текущая версия настроек файла. Не изменяйте это значение, если вы не уверены, что делаете!

---

### PoorItemRequirement
**Тип:** Integer<ExpansionHardlineItemRarity>  
Необходимая репутация игрока для покупки/продажи предмета на рынке с редкостью "poor" (бедный).

---

### CommonItemRequirement
**Тип:** Integer<ExpansionHardlineItemRarity>  
Необходимая репутация игрока для покупки/продажи предмета на рынке с редкостью "common" (обычный).

---

### UncommonItemRequirement
**Тип:** Integer<ExpansionHardlineItemRarity>  
Необходимая репутация игрока для покупки/продажи предмета на рынке с редкостью "uncommon" (необычный).

---

### RareItemRequirement
**Тип:** Integer<ExpansionHardlineItemRarity>  
Необходимая репутация игрока для покупки/продажи предмета на рынке с редкостью "rare" (редкий).

---

### EpicItemRequirement
**Тип:** Integer<ExpansionHardlineItemRarity>  
Необходимая репутация игрока для покупки/продажи предмета на рынке с редкостью "epic" (эпический).

---

### LegendaryItemRequirement
**Тип:** Integer<ExpansionHardlineItemRarity>  
Необходимая репутация игрока для покупки/продажи предмета на рынке с редкостью "legendary" (легендарный).

---

### MythicItemRequirement
**Тип:** Integer<ExpansionHardlineItemRarity>  
Необходимая репутация игрока для покупки/продажи предмета на рынке с редкостью "mythic" (мифический).

---

### ExoticItemRequirement
**Тип:** Integer<ExpansionHardlineItemRarity>  
Необходимая репутация игрока для покупки/продажи предмета на рынке с редкостью "exotic" (экзотический).

---

### ShowHardlineHUD
**Тип:** Boolean  
Включить/выключить отображение индикатора репутации Hardline на основном экране HUD.

---

### UseReputation
**Тип:** Boolean  
Включить/выключить систему репутации Hardline, позволяющую игрокам зарабатывать репутационные очки за определенные действия, такие как уничтожение сущности.

---

### UseFactionReputation
**Тип:** Boolean  
Включить/выключить систему репутации фракций, позволяющую игрокам зарабатывать репутационные очки за действия в рамках каждой фракции, к которой они могут присоединиться.

---

### EnableFactionPersistence
**Тип:** Boolean  
Включить/выключить сохранение фракции, чтобы игроки могли присоединяться к фракции и оставаться в ней после перезагрузки сервера.

---

### EnableItemRarity
**Тип:** Boolean  
Включить/выключить систему редкости предметов. Будет отображать настроенную редкость в подсказках, иконках или некоторых меню.

---

### UseItemRarityOnInventoryIcons
**Тип:** Boolean  
Включить/выключить изменение цвета иконок и слотов предметов в зависимости от их редкости. Эта функция также может быть отключена в настройках клиента игры, если она включена, чтобы игроки могли всегда отключить цвет.

---

### UseItemRarityForMarketPurchase
**Тип:** Boolean  
Включить/выключить, если игроки могут покупать предметы на рынке только в том случае, если у них есть необходимое количество репутационных очков для конкретной редкости предмета. Например, если предмет имеет редкость "Epic", игрок должен иметь нужные репутационные очки, чтобы купить его.

---

### UseItemRarityForMarketSell
**Тип:** Boolean  
Включить/выключить, если игроки могут продавать предметы на рынке только в том случае, если у них есть необходимое количество репутационных очков для конкретной редкости предмета.

---

### MaxReputation
**Тип:** Integer  
Максимальное количество репутационных очков, которое игрок может набрать.

---

### ReputationLossOnDeath
**Тип:** Integer  
Количество репутационных очков, которые игрок теряет при смерти от вражеского игрока или другой сущности.

---

### DefaultItemRarity
**Тип:** Integer<ExpansionHardlineItemRarity>  
Редкость по умолчанию для всех предметов, для которых не указана редкость в массиве "ItemRarity".

---

### EntityReputation
**Тип:** Map<String, Integer>  
Необходимо указать действительное имя сущности и количество репутационных очков, которые будут добавлены или вычтены у игрока при уничтожении этой сущности. Это может быть как базовое имя класса, так и специфическое.

---

### ItemRarity
**Тип:** Map<String, ExpansionHardlineItemRarity>  
Определяет редкость предмета при включенной параметре "EnableItemRarity". Необходимо указать действительное имя базового класса предмета и соответствующую редкость (ExpansionHardlineItemRarity).

Пример:
```
Poor = 1
Common = 2
Uncommon = 3
Rare = 4
Epic = 5
Legendary = 6
Mythic = 7
Exotic = 8
Quest = 9
Collectable = 10
Ingredient = 11
```

```json
{
    "m_Version": 10,
    "PoorItemRequirement": 0,
    "CommonItemRequirement": 0,
    "UncommonItemRequirement": 0,
    "RareItemRequirement": 0,
    "EpicItemRequirement": 0,
    "LegendaryItemRequirement": 0,
    "MythicItemRequirement": 0,
    "ExoticItemRequirement": 0,
    "ShowHardlineHUD": 1,
    "UseReputation": 1,
    "UseFactionReputation": 1,
    "EnableFactionPersistence": 1,
    "EnableItemRarity": 1,
    "UseItemRarityOnInventoryIcons": 1,
    "UseItemRarityForMarketPurchase": 0,
    "UseItemRarityForMarketSell": 0,
    "MaxReputation": 10000,
    "ReputationLossOnDeath": 100,
    "DefaultItemRarity": 2,
    "EntityReputation": {
        "Animal_GallusGallusDomesticus": 1,
        "eAIBase": 100,
        "AnimalBase": 10,
        "ZmbM_SoldierNormal_Base": 20,
        "Animal_UrsusArctos": 50,
        "ZmbM_NBC_Grey": 20,
        "ZombieBase": 10,
        "PlayerBase": 100,
        "Animal_UrsusMaritimus": 50,
        "ZmbM_NBC_Yellow": 20
    },
    "ItemRarity": {
        "aviatorglasses": 3,
        "booniehat_blue": 4,
        "canvas_backpack_red": 4,
        "civsedandoors_driver_black": 4,
        "tomato": 3,
        "joggingshoes_black": 2,
        "sparkplug": 4,
        "mag_cz550_10rnd": 5,
        "flag_chel": 1
    }
}
```
