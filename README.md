---
title: "Streamlit partie 3 - Fonctionnalités avancées"
description: "Découvre les fonctionnalités avancées de Streamlit : menu de navigation, mise en page, page de connexion et déploiement en ligne de l'application."
show_toc: true
---

## Introduction

Il est temps de publier notre Dashboard en ligne pour le rendre accessible à nos clients finaux. Et avant ça, pourquoi ne pas créer un menu et une page de connexion ? Allez, on voit tout ça ensemble 😉👍

![](images/streamlit-intro.webp)

## Objectifs

À la fin de cette ressource, tu seras capable de :

- ✅ Créer un menu de navigation
- ✅ Organiser l'affichage d'une application
- ✅ Créer une page de connexion
- ✅ Mettre ton application en ligne

## Pré-requis

Avoir validé les ressources suivantes :

[Voir la ressource "Streamlit partie 2 - Manipuler des graphiques"](https://simplonco.github.io/data-streamlit-partie-2-manipuler-des-graphiques/)

[Voir la ressource "Git/GitHub 1 : Découvrir GitHub"](https://simplonco.github.io/dev-web-git-github-1-decouvrir-github/)

Pour mettre ton application en ligne, tu auras besoin d'un compte GitHub et de savoir y déposer les fichiers de ton projet dans un dépôt (repository).

## Naviguer facilement dans tes applications Streamlit

### Créer un menu de navigation

![](images/option-menu.png)

**Streamlit Option Menu** est un des modules les plus simples à utiliser pour créer des menus interactifs pour accéder à l'ensemble des sections de notre application.

Il est également possible de ne donner accès à certaines parties de notre application qu'aux personnes qui ont un rôle spécifique (voir la section sur l'authentification ci-dessous).

Ton application est plus structurée qu'une simple single page. L'expérience utilisateur s'en trouve améliorée grâce à une navigation logique et cohérente.

**Comment utiliser Streamlit Option Menu ?**

Documentation : [A simple Streamlit component that allows users to select a single item from a list of options in a menu](https://pypi.org/project/streamlit-option-menu/)

**1. Installer le module Streamlit Option Menu avec pip**

```bash
pip install streamlit-option-menu
```

**2. Importer le module, créer le menu et récupérer la valeur sélectionnée**

```python
import streamlit as st
# Importation du module
from streamlit_option_menu import option_menu

# Création du menu qui va afficher les choix qui se trouvent dans la variable options
selection = option_menu(
            menu_title=None,
            options = ["Accueil", "Photos"]
        )
```

D'autres paramètres permettent de styliser et personnaliser tes menus de navigation, tels que `icons`, `default_index`, `orientation`, etc.

**3. En fonction de l'option sélectionnée, afficher le contenu correspondant dans ton application**

```python
# On indique au programme quoi faire en fonction du choix
if selection == "Accueil":
    st.write("Bienvenue sur la page d'accueil !")
elif selection == "Photos":
    st.write("Bienvenue sur mon album photo")
# ... et ainsi de suite pour les autres pages
```

Streamlit propose aussi un menu natif (`st.navigation`) et une connexion via Google/Microsoft (`st.login`).
{:.alert-info}

### Organiser l'affichage sur Streamlit

**[st.columns()](https://docs.streamlit.io/develop/api-reference/layout/st.columns)**

`st.columns()` sert à diviser la page en plusieurs colonnes pour afficher des éléments côte à côte (au lieu de les uns en dessous des autres). Imagine que ta page Streamlit est une feuille blanche : par défaut, tout est affiché en vertical (de haut en bas). Avec `st.columns()`, tu peux couper la page en colonnes, comme si tu faisais des cases côte à côte.

![](images/colonnes.jpg)

Voici un exemple de code :

```python
import streamlit as st

# Création de 3 colonnes
col1, col2, col3 = st.columns(3)

# Contenu de la première colonne :
with col1:
    st.header("A cat")
    st.image("https://static.streamlit.io/examples/cat.jpg")

# Contenu de la deuxième colonne :
with col2:
    st.header("A dog")
    st.image("https://static.streamlit.io/examples/dog.jpg")

# Contenu de la troisième colonne :
with col3:
    st.header("An owl")
    st.image("https://static.streamlit.io/examples/owl.jpg")
```

Tu peux aussi gérer la taille des colonnes :

```python
# Création de deux colonnes où col2 est deux fois plus large que col1 :
col1, col2 = st.columns([1, 2])
```

**[st.sidebar](https://docs.streamlit.io/develop/api-reference/layout/st.sidebar)**

C'est une zone latérale à gauche de l'application où tu peux placer des éléments de contrôle (boutons, menus déroulants, cases à cocher, etc.).

**Avantage** : Cela permet de libérer de la place dans la zone principale de ton app tout en gardant une interface propre et organisée.

Voici un exemple en photo :

![](images/sidebar.png)

Voici un exemple de code :

```python
import streamlit as st

# On affiche un menu déroulant (selectbox) DANS la barre latérale (sidebar)
# L'utilisateur peut choisir son moyen de contact préféré parmi trois options
add_selectbox = st.sidebar.selectbox(
    "How would you like to be contacted?",  # Question affichée
    ("Email", "Home phone", "Mobile phone")  # Options proposées
)

# Autre façon d'utiliser la sidebar avec un "with", pour grouper plusieurs éléments
with st.sidebar:
    # On affiche des boutons radio dans la sidebar pour choisir un mode de livraison
    add_radio = st.radio(
        "Choose a shipping method",  # Titre de la question
        ("Standard (5-15 days)", "Express (2-5 days)")  # Choix proposés
    )
```

## Sécuriser tes applications Streamlit avec une authentification simple

![](images/streamlit-authenticator.jpg)

Des développeurs ont créé des modules tiers qui fonctionnent avec Streamlit.  
**Streamlit Authenticator** est l'un d'entre eux, il est probablement le plus utilisé. Il permet de mettre en place un système de connexion sécurisé pour contrôler l'accès à tes applications et protéger tes données.

**Voici ses fonctionnalités principales**

- **Authentification par nom d'utilisateur et mot de passe :** Créer un sas de connexion en se basant sur l'identifiant de l'utilisateur et un mot de passe. Il n'est donc pas possible d'accéder aux autres parties de l'application sans être authentifié.
- **Gestion des sessions :** Gérer les sessions utilisateur et contrôler l'accès aux différentes parties de ton application tout au long de la connexion, et ce en fonction des rôles.
- **Protection contre les attaques par force brute :** Implémenter des mesures de sécurité pour empêcher les tentatives de connexion malveillantes, en limitant le nombre de tentatives erronées du mot de passe. Cette protection n'est active que si tu passes le paramètre `max_login_attempts=` à la méthode `login()` (par exemple `authenticator.login(max_login_attempts=5)`).

**Comment utiliser Streamlit Authenticator ?**

Une documentation nous est fournie via le site PyPI : [A secure authentication module to validate user credentials in a Streamlit application.](https://pypi.org/project/streamlit-authenticator/)

Nous allons suivre ce tutoriel en le modifiant un peu pour plus de simplicité :

**1. Installe le module Streamlit Authenticator avec pip**

```bash
pip install streamlit-authenticator==0.4.2
```

La signature de `login()` change selon les versions de Streamlit Authenticator : ce code suppose la version 0.4.2.
{:.alert-info}

**2. Importe le module et crée une instance d'authentification**

```python
import streamlit as st
from streamlit_authenticator import Authenticate

# Nos données utilisateurs doivent respecter ce format
lesDonneesDesComptes = {
    'usernames': {
        'utilisateur': {
            'name': 'utilisateur',
            'password': 'utilisateurMDP',
            'email': 'utilisateur@gmail.com',
            'failed_login_attempts': 0,  # Sera géré automatiquement
            'logged_in': False,          # Sera géré automatiquement
            'roles': ['utilisateur']     # Une liste de rôles
        },
        'root': {
            'name': 'root',
            'password': 'rootMDP',
            'email': 'admin@gmail.com',
            'failed_login_attempts': 0,  # Sera géré automatiquement
            'logged_in': False,          # Sera géré automatiquement
            'roles': ['administrateur']
        }
    }
}

authenticator = Authenticate(
    lesDonneesDesComptes,        # Les données des comptes
    "cookie_mon_app",            # Le nom du cookie
    "remplace-moi-par-une-longue-chaine-aleatoire",  # La clé secrète du cookie
    30,                          # Le nombre de jours avant que le cookie expire
)
```

La clé du cookie sert à signer le cookie qui garde l'utilisateur connecté : ce doit être une longue chaîne aléatoire, connue de toi seul. Tu peux en générer une avec la commande `python -c "import secrets; print(secrets.token_hex(32))"`.

Ne pousse jamais de vrais mots de passe ni la clé du cookie sur GitHub. Utilise `st.secrets` (fichier `.streamlit/secrets.toml` en local, réglage Secrets sur Streamlit Cloud) ou des mots de passe pré-hachés (`Hasher.hash_passwords` de `streamlit_authenticator`).
{:.alert-warning}

**3. Utiliser la méthode `login` pour afficher le formulaire de connexion et vérifier les informations d'identification de l'utilisateur**

```python
authenticator.login()
```

**4. Gérer l'accès en fonction des informations renseignées**

```python
def accueil():
    st.title("Bienvenue sur le contenu réservé aux utilisateurs connectés")


if st.session_state.get("authentication_status"):
    # Message de bienvenue et bouton de déconnexion dans la barre latérale
    st.sidebar.write(f"Bienvenue {st.session_state['name']}")
    authenticator.logout("Déconnexion", "sidebar")
    accueil()

    # Contenu réservé aux administrateurs
    if 'administrateur' in (st.session_state.get('roles') or []):
        st.write("Tu as accès à la partie administration.")

elif st.session_state.get("authentication_status") is False:
    st.error("Le nom d'utilisateur ou le mot de passe est incorrect")
else:
    st.warning("Les champs nom d'utilisateur et mot de passe doivent être remplis")
```

Après la connexion, `st.session_state` contient notamment `authentication_status` (`True` si l'utilisateur est connecté, `False` si les identifiants sont faux, `None` si le formulaire n'a pas encore été envoyé), `name`, `username` et `roles`. On utilise `st.session_state.get(...)`, qui renvoie `None` au lieu de provoquer une erreur si la clé n'existe pas encore.

`st.session_state` est un objet dans Streamlit qui permet de garder des données entre les interactions de l'utilisateur avec l'application. Souviens-toi : à chaque interaction, Streamlit réexécute tout ton script, et les variables Python classiques repartent de zéro. `st.session_state` conserve des valeurs entre les réexécutions du script pendant une même session. Il est remis à zéro si tu rafraîchis la page. C'est le cookie d'authentification qui garde l'utilisateur connecté.

## Publier ton application Streamlit sur Streamlit Cloud

Streamlit Cloud te permet de déployer facilement tes applications Streamlit en ligne, et donc de rendre tes applications accessibles à toute la terre. Voyons les étapes ensemble 😉

**1. Créer un compte Streamlit Cloud (si tu n'en as pas déjà un) :**

- Va sur [https://streamlit.io/](https://streamlit.io/) et clique sur le bouton **"Sign in"** (l'interface de Streamlit Cloud est en anglais).
- Tu peux te connecter avec un compte Google, GitHub ou un e-mail et un mot de passe.

**2. Déposer ton application Streamlit (au minimum le code et le requirements.txt) dans un repository GitHub**

- Vérifie que ton application Streamlit fonctionne correctement sur ton ordinateur
- Si tout est bon, crée un repository GitHub et déposes-y :
  - Le fichier Python de ton application,
  - Le fichier requirements.txt qui liste les bibliothèques Python dont ton application a besoin,
  - Tout autre fichier dont ton application a besoin pour fonctionner

Le fichier **requirements.txt** sert à indiquer toutes les bibliothèques (ou packages) Python dont ton application a besoin pour fonctionner correctement. Quand tu partages ton projet, tu dois dire quelles librairies utiliser, et en quelle version. Le fichier requirements.txt sert exactement à ça.

Liste dans requirements.txt les bibliothèques importées par ton app (par ex. `streamlit`, `pandas`, `streamlit-authenticator==0.4.2`, `streamlit-option-menu`), une par ligne. `pip freeze > requirements.txt` ne convient que dans un environnement virtuel dédié au projet.
{:.alert-info}

**3. Publier ton application sur Streamlit Cloud**

- Connecte-toi à ton compte Streamlit Cloud.
- Clique sur le bouton **"Create app"** et sélectionne l'option GitHub (une connexion te sera peut-être demandée)

![](images/deployer-une-app.png)

- Remplis les instructions à l'écran et clique sur "Deploy". Au bout de quelques secondes/minutes tu obtiendras l'URL de ton application. Bravo !
- Si ton dépôt est privé, ton application n'est visible que par toi : pour la rendre accessible à toute personne disposant du lien, tu dois modifier un paramètre dans les settings.  
  Clique sur les 3 petits points à droite de ton application (voir l'image ci-dessous) et ensuite settings. Ensuite clique dans "Sharing" et choisis l'option **"This app is public and searchable"**.

![](images/parametres-app.png)

Et voilà ! Ton application est accessible à toute personne disposant du lien, et tout ça gratuitement 🤩😎.

![](images/bravo.gif)

Le cloud de Streamlit étant gratuit, il offre des ressources limitées. Si tu as besoin de plus de ressources, tu peux passer à un plan payant. De plus Streamlit Cloud prend en charge les applications Streamlit qui utilisent des bibliothèques Python courantes. Cependant, certaines bibliothèques peuvent nécessiter des installations supplémentaires ou ne pas être encore compatibles.

## Challenge

Dans ce challenge, tu vas devoir créer une application Streamlit qui ressemble aux exemples ci-dessous (les images peuvent être différentes) :

![](images/challenge-connexion.png)

![](images/challenge-accueil.png)

![](images/challenge-photos-chat.png)

Voici les critères :

- L'application devra comporter **une page d'authentification** permettant d'accéder à la page d'accueil et à l'album photo du chat (ou de tout autre animal de ton choix).
- **Les images du chat sont disposées de manière à en avoir 3 sur la même ligne.**
- **Les données des comptes** seront lues dans l'application Streamlit. Elles contiendront les variables suivantes :
  - `name`, `password`, `email`, `failed_login_attempts`, `logged_in` et `roles`
- Le **menu** devra être placé dans la **barre latérale (sidebar)**. Cette barre comprendra également : *Déconnexion* et un message de bienvenue de type *Bienvenue username*.
- Enfin, tu devras **déployer ton application** sur le **cloud de Streamlit**.

### Critères de réussite

- L'URL de l'application permet de la consulter en ligne.
- L'ensemble des critères sont respectés.

---

[Voir la solution](solution){:.alert-info}
