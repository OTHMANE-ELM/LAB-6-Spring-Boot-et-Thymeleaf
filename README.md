# 👥 Spring Boot & Thymeleaf — Gestion des Utilisateurs

> Application web CRUD complète de gestion d'utilisateurs, construite avec **Spring Boot**, **Spring Data JPA**, **Thymeleaf** et **MySQL**. Interface moderne avec validation côté serveur et retour visuel instantané.

---



## 🌟 Aperçu

Cette application permet de gérer une liste d'utilisateurs via une interface web fluide et intuitive. Chaque utilisateur possède un **nom** et une **adresse e-mail**. Les opérations CRUD (Create, Read, Update, Delete) sont entièrement couvertes avec validation des formulaires et affichage des erreurs en temps réel.

---

## ✅ Fonctionnalités

| Fonctionnalité | Description |
|---|---|
| 📋 **Liste des utilisateurs** | Affiche tous les utilisateurs en tableau avec avatars générés dynamiquement |
| ➕ **Ajout d'utilisateur** | Formulaire avec validation `@NotBlank` et feedback d'erreur inline |
| ✏️ **Modification d'utilisateur** | Formulaire pré-rempli avec badge d'identité de l'utilisateur en cours d'édition |
| 🗑️ **Suppression d'utilisateur** | Suppression directe avec redirection vers la liste |
| 🚫 **État vide** | Affichage d'un message convivial quand aucun utilisateur n'existe |
| 🎨 **UI moderne** | Design glassmorphism, animations CSS, responsive, police Inter |
| ⚡ **DevTools** | Rechargement automatique en développement grâce à Spring Boot DevTools |

---

## 🏗️ Architecture du projet

L'application suit l'architecture **MVC (Model – View – Controller)** de Spring :

```
┌─────────────┐    HTTP     ┌──────────────────┐    JPA     ┌──────────────────┐
│   Browser   │ ──────────► │  UserController  │ ─────────► │  UserRepository  │
│  Thymeleaf  │ ◄────────── │   (Controller)   │ ◄───────── │  (CrudRepository)│
└─────────────┘   Template  └──────────────────┘            └──────────────────┘
                                     │                                │
                               ┌─────▼──────┐               ┌────────▼───────┐
                               │    User    │               │     MySQL      │
                               │  (Entity)  │               │   Database     │
                               └────────────┘               └────────────────┘
```

**Couches applicatives :**

- **`domaine/`** — Entité JPA `User` avec contraintes de validation Jakarta
- **`referentiel/`** — `UserRepository` étendant `CrudRepository<User, Long>`
- **`controler/`** — `UserController` gérant toutes les routes HTTP
- **`templates/`** — Vues Thymeleaf : `index.html`, `add-user.html`, `update-user.html`

---

## 🛠️ Stack technique

| Composant | Technologie | Version |
|---|---|---|
| Langage | Java | 17 |
| Framework | Spring Boot | 4.0.3 |
| Moteur de templates | Thymeleaf | 3.x |
| Persistance | Spring Data JPA / Hibernate | — |
| Validation | Jakarta Validation | — |
| Base de données | MySQL | 8.x |
| Build tool | Maven | 3.x |
| Réduction de code | Lombok | — |
| Dev hot-reload | Spring Boot DevTools | — |

---

## 📦 Prérequis

- **JDK 17** ou supérieur
- **Maven 3.x** (ou utiliser le wrapper `./mvnw` inclus)
- **MySQL 8.x** en cours d'exécution
- Un IDE Java (IntelliJ IDEA recommandé)

---

## 🚀 Installation & Lancement

### 1. Cloner le dépôt

```bash
git clone https://github.com/votre-username/spring-boot-thymeleaf.git
cd spring-boot-thymeleaf
```

### 2. Créer la base de données MySQL

```sql
CREATE DATABASE thymeleaf;
```

### 3. Configurer les identifiants MySQL

Éditez `src/main/resources/application.properties` :

```properties
spring.datasource.username=root
spring.datasource.password=votre_mot_de_passe
```

### 4. Lancer l'application

```bash
# Avec le Maven Wrapper (recommandé)
./mvnw spring-boot:run

# Ou avec Maven installé globalement
mvn spring-boot:run
```

### 5. Ouvrir dans le navigateur

```
http://localhost:8080
```

> 💡 `spring.jpa.hibernate.ddl-auto=update` crée automatiquement la table `user` au premier démarrage.

---

## 🗄️ Configuration de la base de données

| Paramètre | Valeur par défaut |
|---|---|
| URL JDBC | `jdbc:mysql://localhost:3306/thymeleaf` |
| Port | `3306` |
| Nom de la base | `thymeleaf` |
| Utilisateur | `root` |
| Mot de passe | *(vide par défaut)* |
| DDL auto | `update` |
| Affichage SQL | `true` (visible dans la console) |

---

## 🔀 Routes de l'application

| Méthode | URL | Description |
|---|---|---|
| `GET` | `/` | Page d'accueil — liste de tous les utilisateurs |
| `GET` | `/signup` | Affiche le formulaire d'ajout |
| `POST` | `/adduser` | Enregistre un nouvel utilisateur |
| `GET` | `/edit/{id}` | Affiche le formulaire de modification |
| `POST` | `/update/{id}` | Met à jour un utilisateur existant |
| `GET` | `/delete/{id}` | Supprime un utilisateur |

---

## 📁 Structure des fichiers

```
Spring Boot et Thymeleaf/
├── src/
│   ├── main/
│   │   ├── java/ma/fst/othmane/
│   │   │   ├── SpringBootEtThymeleafApplication.java   # Point d'entrée
│   │   │   ├── controler/
│   │   │   │   └── UserController.java                 # Toutes les routes HTTP
│   │   │   ├── domaine/
│   │   │   │   └── User.java                           # Entité JPA + validation
│   │   │   └── referentiel/
│   │   │       └── UserRepository.java                 # Interface CRUD JPA
│   │   └── resources/
│   │       ├── application.properties                  # Config Spring Boot & MySQL
│   │       └── templates/
│   │           ├── index.html                          # Liste des utilisateurs
│   │           ├── add-user.html                       # Formulaire d'ajout
│   │           └── update-user.html                    # Formulaire de modification
│   └── test/
│       └── java/ma/fst/othmane/
│           └── SpringBootEtThymeleafApplicationTests.java
├── pom.xml                                             # Dépendances Maven
└── mvnw / mvnw.cmd                                     # Maven Wrapper
```

---

## 🎬 Démonstration vidéo



https://github.com/user-attachments/assets/2d566d61-24cf-43db-8bf2-57a54f9f9332



## 👤 Auteur

**Othmane EL MATLINI** 

---

> ⭐ *N'hésitez pas à mettre une étoile si ce projet vous a été utile !*
