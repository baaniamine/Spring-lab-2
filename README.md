# Projet Java — Injection de Dépendances avec Spring (IoC/DI)

## 📋 Description

Ce projet illustre le principe d'**Inversion de Contrôle (IoC)** et d'**Injection de Dépendances (DI)** en Java à l'aide du framework **Spring**. Il est structuré en trois couches distinctes :

- **Couche DAO** (`dao`) : accès aux données (simulation)
- **Couche Métier** (`metier`) : logique métier
- **Couche Présentation** (`presentation`) : point d'entrée de l'application

L'injection est réalisée de **deux manières** : par annotations Spring (`@Autowired`, `@Component`, `@Profile`) et par fichier de configuration XML (`applicationContext.xml`).

---

## 🏗️ Architecture du Projet

```
src/
├── main/java/
│   ├── dao/
│   │   ├── IDao.java           # Interface DAO
│   │   ├── DaoImpl.java        # Implémentation "prod" (retourne 500.0)
│   │   ├── DaoImpl2.java       # Implémentation "dev"  (retourne 150.0)
│   │   └── DaoImpl3.java       # Implémentation "dev"  (retourne 300.0)
│   ├── metier/
│   │   ├── IMetier.java        # Interface Métier
│   │   └── MetierImpl.java     # Implémentation (calcul = valeur × 2)
│   └── presentation/
│       └── Presentation2.java  # Injection par annotations + profils Spring
└── test/
    ├── java/presentation/
    │   └── PresentationXML.java # Injection par fichier XML
    └── resources/
        └── applicationContext.xml  # Configuration Spring XML
```

---

## ⚙️ Fonctionnement

### 1. Injection par Annotations (`Presentation2.java`)

La classe `Presentation2` utilise les annotations Spring pour configurer le contexte et activer un **profil** au démarrage :

```java
AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext();
context.getEnvironment().setActiveProfiles("prod"); // ou "dev"
context.register(Presentation2.class);
context.refresh();
```

Le profil actif détermine quelle implémentation de `IDao` est chargée :

| Profil | Bean actif | Valeur retournée | Résultat (`calcul()`) |
|--------|-----------|------------------|-----------------------|
| `prod` | `DaoImpl`  | 500.0            | **1000.0**            |
| `dev`  | `DaoImpl2` | 150.0            | **300.0**             |
| `dev`  | `DaoImpl3` | 300.0            | **600.0**             |

### 2. Injection par XML (`PresentationXML.java`)

Le fichier `applicationContext.xml` déclare les beans et leurs dépendances de manière explicite :

```xml
<bean id="dao"    class="dao.DaoImpl"/>
<bean id="dao2"   class="dao.DaoImpl2"/>

<bean id="metier" class="metier.MetierImpl">
    <property name="dao" ref="dao"/>  <!-- Injection par setter -->
</bean>
```

Le contexte Spring est chargé via :

```java
ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");
IMetier metier = (IMetier) context.getBean("metier");
System.out.println("Résultat (XML) = " + metier.calcul());
```

---

## 🔌 Interfaces

### `IDao`
```java
public interface IDao {
    double getValue();
}
```

### `IMetier`
```java
public interface IMetier {
    double calcul();
}
```

---

## 🏷️ Annotations Spring utilisées

| Annotation | Rôle |
|------------|------|
| `@Component("nom")` | Déclare un bean Spring avec un identifiant |
| `@Profile("profil")` | Active le bean uniquement pour le profil donné |
| `@Autowired` | Injection automatique de dépendance |
| `@Qualifier("nom")` | Spécifie quel bean injecter lorsqu'il y a plusieurs candidats |
| `@Configuration` | Marque une classe comme source de configuration Spring |
| `@ComponentScan` | Indique les packages à scanner pour détecter les beans |

---

---

## 🖥️ Captures d'exécution

### Exécution avec profil `prod` → `DaoImpl` (valeur = 500.0)

```
Version de production
Résultat = 1000.0
```
<img width="1751" height="894" alt="image" src="https://github.com/user-attachments/assets/63cd288a-74e3-4afd-8448-a0af536c8974" />


### Exécution avec profil `dev` → `DaoImpl2` (valeur = 150.0)

```
Version de développement
Résultat = 300.0
```
<img width="1600" height="732" alt="image" src="https://github.com/user-attachments/assets/94636a9e-7d66-458e-8601-2b90d8beffb1" />

### Exécution via XML → `DaoImpl` (valeur = 500.0)

```
Version de production
Résultat (XML) = 1000.0
```
<img width="1919" height="813" alt="image" src="https://github.com/user-attachments/assets/052a743b-7452-41a4-b1e4-84aa3ddd26ca" />


---

**Couplage faible** : `MetierImpl` dépend uniquement de l'interface `IDao`, jamais d'une implémentation concrète.
