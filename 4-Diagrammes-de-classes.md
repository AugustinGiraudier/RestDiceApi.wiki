# Diagrammes de Classe

# Global

```mermaid
classDiagram
direction LR

    Stub ..|> IDataManager
    DataBaseLinker ..|> IDataManager
    ModelManager --> IDataManager

    Game --> DiceType
    DiceType --> Dice
    Dice --> DiceSideType
    DiceSideType--> DiceSide
    SecureRandomizer ..|> IRandomizer
    Dice --> IRandomizer

    ModelManager ..> Dice
    ModelManager ..> DiceSide
    ModelManager ..> Game

    GameEntity --> DiceTypeEntity
    DiceTypeEntity --> DiceEntity
    DiceEntity --> DiceSideTypeEntity
    DiceSideTypeEntity --> DiceSideEntity
    DiceLauncherDbContext-->DiceSideEntity
    DiceLauncherDbContext-->DiceEntity
    DiceLauncherDbContext-->GameEntity

    DataBaseLinker --> DiceLauncherDbContext
    StubedDatabaseLinker ..|> DataBaseLinker
    StubedDatabaseLinker ..> Stub
    DataBaseLinker ..> Extentions

    Extentions ..> Game
    Extentions ..> DiceSideEntity
    Extentions ..> Dice
    Extentions ..> DiceEntity
    Extentions ..> DiceSide
    Extentions ..> GameEntity

```

Voici le **diagramme de classe** du projet.

Ici, toutes les méthodes et les attributs ne sont pas listés car il s'agit de montrer une **image globale** de l'**architecture**.

Le détail des attributs et méthodes sera explicité dans les parties suivantes avec des explications ciblées sur des parties du projet.

On peut tout de même noter l'articulation du projet autour des classes du **model** et des classes d'**entité** qui permettent la persistance des données via le **DbContext**, le M**odelManager** et le **IDataManager**.

# Détails
## Model

```mermaid
classDiagram
direction LR

    Game --> "*" DiceType : -dices
    DiceType --> "1" Dice : +Prototype
    Dice --> "*" DiceSideType : -sidesTypes
    DiceSideType --> "1" DiceSide : +Prototype
    Dice --> "1" IRandomizer : -randomizer

    class Game{
        +Id long
        +LaunchDices() List~DiceSide~ 
        +AddDiceType(DiceType dt) void
        +RemoveDiceType(DiceType dt) void
    }
    class IRandomizer{
        <<interface>>
        +GetRandomInt(int min, int max) int
    }
    class Dice{
        +GetTotalSides() int
        +GetRandomSide() DiceSide
        +this([int index]) DiceSide
        +AddSide(DiceSideType sideT) void
        +RemoveSideType(DiceSideType sideT) void
    }
    class DiceSide{
        +Id long
        +Image String
    }
    class DiceType{
        +NbDices int
        +AddDices(int nbToAdd) void
        +RemoveDices(int nbToAdd) void
    }
    class DiceSideType{
        +NbDices int
        +AddSides(int nbToAdd) void
        +RemoveSides(int nbToAdd) void
    }

```

Ici, les Classes **Game**, **Dice** et **DiceSide** sont les classes principales qui correspondent à une **entité concrète** du jeu (une partie, un dé et une face).

Les autres classes **DiceType** et **DiceSideType** peuvent êtres considérées en termes de base de données comme des classes de **"jointure"**. En effet, elles permettent de faire le lien entre un **protoype** et un **nombre d'entité**.

Par exemple, pour stocker 5 dés d'un même type, nous d'avons besoin que d'une instance de Dice et une instance de DiceType.

Notons également que les classes du model **n'ont pas conscience** de leur(s) **possesseur(s)**. (ex : un dé ne sait pas dans quelle(s) partie(s) il est contenu).

Pour finir, La classe **Dice** possède un attribut de type **IRandomizer** injecté à sa construction. Il permet la génération de **nombre aléatoire** pour le choix de la face retenue lors des tirages. Par la suite, on pourra imaginer ajouter des tirages **aléatoires non uniformes** par exemple.

## Entités

```mermaid
classDiagram
direction LR


    GameEntity --> "*" DiceTypeEntity : +DiceTypes
    DiceTypeEntity --> "1" DiceEntity : +Prototype
    DiceTypeEntity --> "1" GameEntity : +Game
    DiceEntity --> "*" DiceSideTypeEntity : Sides
    DiceSideTypeEntity --> "1" DiceSideEntity : +Prototype
    DiceSideTypeEntity --> "1" DiceEntity : +Dice
    
    
    DiceLauncherDbContext--> "*" DiceSideEntity : +Sides
    DiceLauncherDbContext--> "*" DiceEntity : +Dices
    DiceLauncherDbContext--> "*" GameEntity : +Games




    class DiceEntity{
        +Id long
    }
    class DiceLauncherDbContext{

    }
    class DiceSideEntity{
        +Id long
        +Image string
    }
    class DiceSideTypeEntity{
        +NbDice int
        +Side_FK int
        +Dice_FK int
    }
    class DiceTypeEntity{
        +NbDice int
        +Dice_FK int
        +Game_FK int
    }
    class GameEntity{
        +Id long
    }

```

Ici, nous pouvons observer que les **classes entités** sont directement calqués sur les **classes du model** à l'exception de l'ajout explicite des **foreign keys** ainsi que de l'ajout du **lien bi-directionnel** entre les classes Type et leur conteneur.

La **base de données** en elle même est gérée par le **DbContext** et l'on peut voir qu'il ne détent des **collections** que des classes **GameEntity**, **DiceEntity** et **DiceSideEntity**. En effet, la logique de l'application requiers que l'on n'ait pas à rechercher des jointures par le biais du dbContext mais simplement de les traiter en récupérant l'entité concrète à laquelle elles sont ratachées.


## Conversions Model-Entités

```mermaid
classDiagram
direction LR

    Game --> DiceType
    DiceType --> Dice
    Dice --> DiceSideType
    DiceSideType--> DiceSide

    GameEntity --> DiceTypeEntity
    DiceTypeEntity --> DiceEntity
    DiceEntity --> DiceSideTypeEntity
    DiceSideTypeEntity --> DiceSideEntity

    DataBaseLinker ..> Extentions

    Extentions ..> Game
    Extentions ..> DiceSideEntity
    Extentions ..> Dice
    Extentions ..> DiceEntity
    Extentions ..> DiceSide
    Extentions ..> GameEntity

    class Extentions{
        +ToModel(this DiceSideEntity)$ : DiceSide
        +ToEntity(this DiceSide)$ : DiceSideEntity

        +ToModel(this DiceEntity)$ : Dice
        +ToEntity(this Dice)$ : DiceEntity

        +ToModel(this DiceSideTypeEntity)$ : DiceSideType
        +ToEntity(this DiceSideType)$ : DiceSideTypeEntity

        +ToModel(this DiceTypeEntity)$ : DiceType
        +ToEntity(this DiceType)$ : DiceTypeEntity

        +ToModel(this GameEntity)$ : Game
        +ToEntity(this Game)$ : GameEntity
    }


```

Le projet DiceLauncher embarque un système de conversion entre classes Model et Entiés. Pour cela, le DatabaseLinker (voir [Model et facade](#ModelFacade)) utilise les méthodes statiques de la classe Extention.

Chacune de ces méthodes renvoie un objet Model à partir d'un objet Entité ou inversement en prenant soin de respecter le suivi des entités liées. 


## Model et façade
<a id="ModelFacade"></a>
```mermaid
classDiagram
direction LR

    ModelManager --> IDataManager : -dataManager

    Game --> DiceType
    DiceType --> Dice
    Dice --> DiceSideType
    DiceSideType--> DiceSide

    ModelManager ..> Dice
    ModelManager ..> DiceSide
    ModelManager ..> Game

    class ModelManager{
        +AddDice(Dice d) Task~bool~
        +AddGame(Game g) Task~bool~

        +AddDiceToGame(Game g, Dice d, int nbToAdd) Task~bool~
        +AddSideToDice(Dice d, DiceSide ds, int nbToAdd) Task~bool~

        +RemoveDiceFromGame(Game g, Dice d, int nbToRm) Task~bool~
        +RemoveSideFromDice(Dice d, DiceSide ds, int nbToRm) Task~bool~

        +GetDiceCount() Task~int~
        +GetSideCount() Task~int~
        +GetGameCount() Task~int~

        +GetAllSides() Task~IEnumerable_DiceSide~
        +GetAllDices() Task~IEnumerable_Dice~
        +GetAllGames() Task~IEnumerable_Game~

        +GetSomeSides(int nb, int page) Task~IEnumerable_DiceSide~
        +GetSomeDices(int nb, int page) Task~IEnumerable_Dice~
        +GetSomeGames(int nb, int page) Task~IEnumerable_Game~

        +RemoveDice(Dice d) Task~bool~
        +RemoveGame(Game g) Task~bool~
    }
    class IDataManager{

    }

```

Afin de gérer au mieux la **persistance** de l'application ainsi que l'**encapsulation** des données du **model**, le rôle du **ModelManager** s'apparente à celui d'une **Façade** ; il faut alors forcément passer par l'instance du manager pour dialoguer avec le model.

Le Model Manager détient une instance d'un **IDataManager** injecté à sa construction. 

Ce DataManager gère la **persistance** des données ainsi que leur **récupération**.

## DataManager et Base Stubée

```mermaid
classDiagram
direction BT

    Stub ..|> IDataManager
    DataBaseLinker ..|> IDataManager

    StubedDatabaseLinker ..|> DataBaseLinker
    StubedDatabaseLinker ..> Stub


    class IDataManager{
        <<interface>>
        +AddDice(Dice d) Task~bool~
        +AddGame(Game g) Task~bool~
        +AddSide(DiceSide ds) Task~bool~

        +AddDiceToGame(Game g, Dice d, int nbToAdd) Task~bool~
        +AddSideToDice(Dice d, DiceSide ds, int nbToAdd) Task~bool~

        +RemoveDiceFromGame(Game g, Dice d, int nbToRm) Task~bool~
        +RemoveSideFromDice(Dice d, DiceSide ds, int nbToRm) Task~bool~

        +GetDiceCount() Task~int~
        +GetSideCount() Task~int~
        +GetGameCount() Task~int~

        +GetAllSides() Task~IEnumerable_DiceSide~
        +GetAllDices() Task~IEnumerable_Dice~
        +GetAllGames() Task~IEnumerable_Game~

        +GetSomeSides(int nb, int page) Task~IEnumerable_DiceSide~
        +GetSomeDices(int nb, int page) Task~IEnumerable_Dice~
        +GetSomeGames(int nb, int page) Task~IEnumerable_Game~

        +RemoveDice(Dice d) Task~bool~
        +RemoveGame(Game g) Task~bool~
        +RemoveSide(DiceSide ds) Task~bool~
    }

```

Le **DataManger** possède toutes les méthodes de dialogue avec la gestion des données (méthodes **CRUD**). Il recoit en paramètre des ses méthodes des **objets du model**.

A ce jour, **trois alternatives** sont possibles pour réaliser **IDataManger** : 

* *Stub* : il récupère des données pré-écrites et ne procède à aucun traitement lors de l'insertion, la mise à jour ou la suppression de données.
* *DataBaseLinker* : Il gère le lien avec une base de données locale et utilise les entités.
* *StubedDataBaseLinker* : il hérite de DatbaseLinker mais ajoute des données issues du Stub en début d'éxécution.




[<-- Retour au Home](Home)