# TP : Couplage Faible et Injection de Dépendances en Java

## Objectif
Ce travail pratique a pour objectif de comprendre et d’appliquer les notions de couplage faible, de programmation orientée interface et d’injection de dépendances en Java.

---

## Technologies utilisées
- Java
- Spring Framework
- Git / GitHub

---

## Travail réalisé

### 1. Création de l’interface IDao
Création de l’interface `IDao` contenant la méthode `getData()`, permettant d’abstraire la source de données.

### 2. Implémentation de l’interface IDao
Création d’une classe implémentant `IDao` afin de fournir une donnée simulée.

### 3. Création de l’interface IMetier
Création de l’interface `IMetier` avec la méthode `calcul()`, représentant la logique métier.

### 4. Implémentation de l’interface IMetier (couplage faible)
Création d’une classe implémentant `IMetier` en utilisant une dépendance de type `IDao`, ce qui permet un couplage faible.

---

## Injection des dépendances

### a. Instanciation statique
Les dépendances sont injectées manuellement dans la classe de présentation à l’aide du constructeur ou d’un setter.

### b. Instanciation dynamique
L’instanciation des classes est réalisée dynamiquement à l’aide de la réflexion Java, en lisant les noms des classes depuis un fichier de configuration.

### c. Injection avec le framework Spring

#### Version XML
Les beans sont configurés dans un fichier XML et injectés via le conteneur Spring.

#### Version annotations
L’injection est réalisée à l’aide des annotations Spring telles que `@Component` et `@Autowired`.

---

## Organisation du projet
Le projet est structuré en plusieurs packages :
- `dao` : couche d’accès aux données
- `metier` : couche métier
- `presentation` : classes de test et de présentation

---


## Conclusion
Ce TP a permis de comprendre l’intérêt du couplage faible et de l’injection de dépendances, ainsi que le rôle du framework Spring dans la conception d’applications Java modulaires et maintenables.

---

