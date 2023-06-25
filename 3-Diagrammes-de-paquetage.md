# Diagrammes de paquetage

## Global

```mermaid
flowchart LR

    %% ========================================================= %%
    %% =======================  Graphs  ======================== %%
    %% ========================================================= %%


    subgraph Application[Application]
    Programme
    end

    subgraph BuisnessLib[BuisnessLib]
    IDataManager
    ModelManager
    end

    subgraph EntitiesLib[EntitiesLib]
    DiceEntity
    DiceLauncherDbContext
    DiceSideEntity
    DiceSideTypeEntity
    DiceTypeEntity
    GameEntity
    end

    subgraph EntitiesToModel[EntitiesToModel]
    DataBaseLinker
    Extentions
    end

    subgraph ModelAppLib[ModelAppLib]
    Dice
    DiceSide
    DiceType
    DiceSideType
    Game
    IRandomizer
    end

    subgraph StubEntitiesLib[StubEntitiesLib]
    StubedDatabaseLinker
    end

    subgraph StubLib[StubLib]
    Stub
    end

    subgraph UtilsLib[Utils]
    SecureRandomizer
    end
    
    %% ========================================================= %%
    %% =====================  Relations  ======================= %%
    %% ========================================================= %%
    
    DataBaseLinker --> DiceLauncherDbContext
    DataBaseLinker --> IDataManager
    DataBaseLinker --> Extentions

    StubedDatabaseLinker --> DataBaseLinker
    StubedDatabaseLinker --> Stub

    Extentions-->Dice
    Extentions-->DiceSide
    Extentions-->Game
    Extentions-->DiceEntity
    Extentions-->DiceSideEntity
    Extentions-->GameEntity

    ModelManager-->Game
    ModelManager-->Dice
    ModelManager-->DiceSide
    ModelManager-->IDataManager

    DiceLauncherDbContext --> DiceEntity
    DiceLauncherDbContext --> DiceSideEntity
    DiceLauncherDbContext --> GameEntity

    DiceEntity --> DiceSideTypeEntity
    DiceSideTypeEntity --> DiceSideEntity
    DiceTypeEntity --> DiceEntity
    GameEntity --> DiceTypeEntity

    Dice-->DiceSideType
    Dice-->IRandomizer
    DiceType-->Dice
    Game-->DiceType
    DiceSideType-->DiceSide
    
    Programme-->ModelManager
    Stub-->IDataManager
    SecureRandomizer-->IRandomizer

    style Application fill:#005F72
    style BuisnessLib fill:#089495
    style StubLib fill:#B93D00
    style EntitiesLib fill:#EE9B00,color:black
    style UtilsLib fill:#E7D9A8,color:black
    style EntitiesToModel fill:#CC6601
    style ModelAppLib fill:#93D2BD,color:black
    style StubEntitiesLib fill:#9D2227
    
```

Le diagramme de **package global** permet de situer chaque classe par rapport au reste du **projet**, mais il ne constitue pas la source d'information la plus lisible.

Voila pourquoi, chaque partie est reprise en **détail** par la suite.

## Global simplifié

```mermaid
flowchart TD

    style Application fill:#005F72
    style BuisnessLib fill:#089495
    style StubLib fill:#B93D00
    style EntitiesLib fill:#EE9B00,color:black
    style UtilsLib fill:#E7D9A8,color:black
    style EntitiesToModel fill:#CC6601
    style ModelAppLib fill:#93D2BD,color:black
    style StubEntitiesLib fill:#9D2227

    
    EntitiesToModel --> BuisnessLib
    EntitiesToModel --> EntitiesLib

    Application --> BuisnessLib

    BuisnessLib --> UtilsLib


    StubEntitiesLib --> StubLib
    StubEntitiesLib --> EntitiesToModel

    StubLib --> BuisnessLib

    UtilsLib -->  ModelAppLib

```

Sur ce diagramme, nous pouvons voir les dépendances des différents packages du projet que nous allons résumer ici :

* *Application* : détient un programme de tests fonctionnels
* *ModelAppLib* : détient les classes du model du projet
* *EntitiesLib* : détient les entités nécéssaires au stockage en base de données
* *StubLib* : détient les classes relatives à la création de données en dur.
* *BuisnessLib* : détient la façade du model ainsi que l'interface de gestion de persistance des données
* *UtilsLib* : détient les classes constituant des outils
* *EntitiesToModel* : détient tous les liens nécéssaires entre model et entités (DatabaseLinker & extentions de conversion)
* *StubEntitiesLib* : permet d'isoler le DataBaseLinker avec stub inclus

Les flèches désignent les inclusions inter-packages.


# Détails

## Model et Facade

```mermaid
flowchart LR

    %% ========================================================= %%
    %% =======================  Graphs  ======================== %%
    %% ========================================================= %%


    subgraph Application[Application]
    Programme
    end

    subgraph BuisnessLib[BuisnessLib]
    IDataManager
    ModelManager
    end

    subgraph ModelAppLib[ModelAppLib]
    Dice
    DiceSide
    DiceType
    DiceSideType
    Game
    IRandomizer
    end
    
    %% ========================================================= %%
    %% =====================  Relations  ======================= %%
    %% ========================================================= %%

    ModelManager-->Game
    ModelManager-->Dice
    ModelManager-->DiceSide
    ModelManager-->IDataManager

    Dice-->DiceSideType
    Dice-->IRandomizer
    DiceType-->Dice
    Game-->DiceType
    DiceSideType-->DiceSide
    
    Programme-->ModelManager

    style Application fill:#005F72
    style BuisnessLib fill:#089495
    style ModelAppLib fill:#93D2BD,color:black
    
```

On peut voir que le package **Model** **encapsule** les classes brutes du model et donc leurs **données**.  
Elles peuvent donc aisément être **incluses** à un autre projet sans apporter le manager et la gestion de la persistance.

Le package **Buisness** permet d'**interfacer** l'accès aux données du model grace à un **pattern façade**. L'application peut donc communiquer avec un intermédiaire sans avoir à requêter directement le model.


## Injection du randomizer

```mermaid
flowchart LR

    %% ========================================================= %%
    %% =======================  Graphs  ======================== %%
    %% ========================================================= %%

    subgraph ModelAppLib[ModelAppLib]
    Dice
    DiceSide
    DiceType
    DiceSideType
    Game
    IRandomizer
    end

    subgraph UtilsLib[Utils]
    SecureRandomizer
    end
    
    %% ========================================================= %%
    %% =====================  Relations  ======================= %%
    %% ========================================================= %%

    Dice-->DiceSideType
    Dice-->IRandomizer
    DiceType-->Dice
    Game-->DiceType
    DiceSideType-->DiceSide

    SecureRandomizer-->IRandomizer

    style UtilsLib fill:#E7D9A8,color:black
    style ModelAppLib fill:#93D2BD,color:black
    
```

Ici, on peut voir que le model embarque son **interface de gestion de nombre alèatoire**. Par ce biais il impose une fonctionnalité au générateur. Néamoins, le **randomizer concret** pourra être **injecté** depuis un **autre package** comme ici avec le **SecureRandomizer** du package **UtilsLib**.

## Data Managers

```mermaid
flowchart TB

    %% ========================================================= %%
    %% =======================  Graphs  ======================== %%
    %% ========================================================= %%

    subgraph BuisnessLib[BuisnessLib]
    IDataManager
    ModelManager
    end

    subgraph EntitiesToModel[EntitiesToModel]
    DataBaseLinker
    Extentions
    end

    subgraph StubLib[StubLib]
    Stub
    end
    
    %% ========================================================= %%
    %% =====================  Relations  ======================= %%
    %% ========================================================= %%
    
    DataBaseLinker --> IDataManager
    DataBaseLinker --> Extentions

    ModelManager-->IDataManager
    
    Stub-->IDataManager

    style EntitiesToModel fill:#CC6601
    style BuisnessLib fill:#089495
    style StubLib fill:#B93D00
    
```

Le **DataManager** et le **ModelManager** sont isolés dans un package car ils constituent l'**accès** et le **stockage** des données du **model**.

On peut voir que ce systeme rend cette gestion parfaitement **paramétrable** puisque l'on peut aussi bien utiliser un **stub** ou un **database Linker** qui déploiera de son coté une panoplie de classes afin de gérér les méthodes **CRUD**.

## Conversion Model & Entités

```mermaid
flowchart LR

    %% ========================================================= %%
    %% =======================  Graphs  ======================== %%
    %% ========================================================= %%


    subgraph EntitiesLib[EntitiesLib]
    DiceEntity
    DiceLauncherDbContext
    DiceSideEntity
    DiceSideTypeEntity
    DiceTypeEntity
    GameEntity
    end

    subgraph EntitiesToModel[EntitiesToModel]
    DataBaseLinker
    Extentions
    end

    subgraph ModelAppLib[ModelAppLib]
    Dice
    DiceSide
    DiceType
    DiceSideType
    Game
    IRandomizer
    end
    
    %% ========================================================= %%
    %% =====================  Relations  ======================= %%
    %% ========================================================= %%
    
    DataBaseLinker --> DiceLauncherDbContext
    DataBaseLinker --> Extentions

    Extentions-->Dice
    Extentions-->DiceSide
    Extentions-->Game
    Extentions-->DiceEntity
    Extentions-->DiceSideEntity
    Extentions-->GameEntity

    DiceLauncherDbContext --> DiceEntity
    DiceLauncherDbContext --> DiceSideEntity
    DiceLauncherDbContext --> GameEntity

    DiceEntity --> DiceSideTypeEntity
    DiceSideTypeEntity --> DiceSideEntity
    DiceTypeEntity --> DiceEntity
    GameEntity --> DiceTypeEntity

    Dice-->DiceSideType
    Dice-->IRandomizer
    DiceType-->Dice
    Game-->DiceType
    DiceSideType-->DiceSide

    style EntitiesLib fill:#EE9B00,color:black
    style EntitiesToModel fill:#CC6601
    style ModelAppLib fill:#93D2BD,color:black
    
```

Ici, on peut voir que les deux package **Model** et **Entités** n'ont **pas de liens d'inculsion** l'un avec l'autre. Ceci force un passage par les classes du package **EntitiesToModel** et garantie une **modularité** importante.


## Base de donnée stubée

```mermaid
flowchart LR

    %% ========================================================= %%
    %% =======================  Graphs  ======================== %%
    %% ========================================================= %%

    subgraph EntitiesToModel[EntitiesToModel]
    DataBaseLinker
    Extentions
    end

    subgraph StubEntitiesLib[StubEntitiesLib]
    StubedDatabaseLinker
    end

    subgraph StubLib[StubLib]
    Stub
    end
    
    %% ========================================================= %%
    %% =====================  Relations  ======================= %%
    %% ========================================================= %%
    
    DataBaseLinker --> Extentions

    StubedDatabaseLinker --> DataBaseLinker
    StubedDatabaseLinker --> Stub

    style StubLib fill:#B93D00
    style EntitiesToModel fill:#CC6601
    style StubEntitiesLib fill:#9D2227
    
```

Ici, on voit que la **base de données stubée** vient dans un package différent de sa version classique. Cela permet de pouvoir les **exclure facilement** d'une version de **production**.



[<-- Retour au Home](Home)