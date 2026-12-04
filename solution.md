---
title: "Streamlit partie 3 - Fonctionnalités avancées - Solution"
description: "Solution du challenge : une application Streamlit avec page de connexion, menu dans la barre latérale, album photo sur 3 colonnes et déploiement sur Streamlit Cloud."
show_toc: true
parent: "Streamlit partie 3 - Fonctionnalités avancées"
---

Voici une solution possible du challenge. Ce n'est pas la seule : si ton application respecte les critères, ton code est tout aussi valable !

## Préparer le projet

Dans le dossier de ton projet, avec ton environnement virtuel activé, installe les deux modules utilisés :

```bash
pip install streamlit-authenticator==0.4.2 streamlit-option-menu
```

Puis organise ton projet ainsi :

```
mon-album/
├── app.py
├── requirements.txt
├── .gitignore
├── .streamlit/
│   └── secrets.toml
└── images/
    ├── accueil.gif
    ├── chat1.jpg
    ├── chat2.jpg
    └── chat3.jpg
```

Les images sont libres : choisis celles que tu veux et adapte les chemins dans le code.

## Garder la clé du cookie secrète

La clé du cookie ne doit pas être écrite dans le code que tu pousses sur GitHub. On la range dans le fichier `.streamlit/secrets.toml`, que Streamlit lit automatiquement :

```toml
cookie_key = "colle-ici-une-longue-chaine-aleatoire"
```

Génère la chaîne aléatoire avec `python -c "import secrets; print(secrets.token_hex(32))"`.

Ajoute ce fichier au `.gitignore` pour qu'il ne parte jamais sur GitHub :

```
.streamlit/secrets.toml
```

Dans le code, on lit la clé avec `st.secrets["cookie_key"]`.

## Le code de l'application

```python
import streamlit as st
from streamlit_authenticator import Authenticate
from streamlit_option_menu import option_menu

# Données des comptes (comptes de démonstration)
lesDonneesDesComptes = {
    'usernames': {
        'utilisateur': {
            'name': 'utilisateur',
            'password': 'utilisateurMDP',
            'email': 'utilisateur@gmail.com',
            'failed_login_attempts': 0,  # Sera géré automatiquement
            'logged_in': False,          # Sera géré automatiquement
            'roles': ['utilisateur']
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
    lesDonneesDesComptes,      # Les données des comptes
    "cookie_album_chat",       # Le nom du cookie
    st.secrets["cookie_key"],  # La clé secrète du cookie, lue dans les secrets
    30,                        # Le nombre de jours avant que le cookie expire
)

# Formulaire de connexion
authenticator.login()


def accueil():
    st.title("Bienvenue sur ma page")
    st.image("images/accueil.gif")


def album():
    st.title("Bienvenue dans l'album de mon chat 🐱")
    # 3 colonnes pour avoir 3 images sur la même ligne
    col1, col2, col3 = st.columns(3)
    with col1:
        st.image("images/chat1.jpg")
    with col2:
        st.image("images/chat2.jpg")
    with col3:
        st.image("images/chat3.jpg")


if st.session_state.get("authentication_status"):
    with st.sidebar:
        # Message de bienvenue et bouton de déconnexion
        st.write(f"Bienvenue *{st.session_state['name']}*")
        authenticator.logout("Déconnexion")

        # Menu de navigation
        selection = option_menu(
            menu_title=None,
            options=["Accueil", "Les photos de mon chat"],
        )

    if selection == "Accueil":
        accueil()
    elif selection == "Les photos de mon chat":
        album()

elif st.session_state.get("authentication_status") is False:
    st.error("Le nom d'utilisateur ou le mot de passe est incorrect")
else:
    st.warning("Les champs nom d'utilisateur et mot de passe doivent être remplis")
```

Lance l'application depuis le dossier du projet avec `streamlit run app.py`, puis connecte-toi avec `root` / `rootMDP` ou `utilisateur` / `utilisateurMDP`.

Les mots de passe de cet exemple sont des comptes de démonstration écrits en clair. Pour une vraie application, range aussi les comptes dans les secrets, ou enregistre des mots de passe pré-hachés (`Hasher.hash_passwords`).
{:.alert-warning}

## Explications

- **Les données des comptes** contiennent les clés demandées : `name`, `password`, `email`, `failed_login_attempts`, `logged_in` et `roles` (une liste de rôles).
- **`authenticator.login()`** affiche le formulaire de connexion tant que l'utilisateur n'est pas connecté. Une fois les identifiants vérifiés, il remplit `st.session_state` : `authentication_status`, `name`, `username`, `roles`.
- **Le `if` / `elif` / `else`** affiche le contenu selon `st.session_state.get("authentication_status")` : `True` (connecté), `False` (identifiants incorrects) ou `None` (formulaire pas encore envoyé).
- **La barre latérale** : tout ce qui est écrit dans le bloc `with st.sidebar:` s'affiche dans la barre latérale : le message de bienvenue, le bouton *Déconnexion* créé par `authenticator.logout()`, puis le menu `option_menu`.
- **Le menu** renvoie l'option choisie dans `selection`. À chaque clic dans le menu, Streamlit réexécute le script et appelle la fonction de la page choisie (`accueil()` ou `album()`).
- **L'album** utilise `st.columns(3)` pour placer les 3 images côte à côte, sur la même ligne.

## Déployer l'application

1. Crée le fichier `requirements.txt` avec les bibliothèques importées par l'application :

   ```
   streamlit
   streamlit-authenticator==0.4.2
   streamlit-option-menu
   ```

2. Pousse sur GitHub `app.py`, `requirements.txt`, `.gitignore` et le dossier `images` (mais pas `.streamlit/secrets.toml`, exclu par le `.gitignore`).
3. Sur Streamlit Cloud, crée l'application à partir de ton dépôt. Avant de cliquer sur "Deploy", ouvre **Advanced settings** et colle le contenu de ton `secrets.toml` dans le champ **Secrets** (tu peux aussi le faire après coup dans les **Settings** de l'application, onglet **Secrets**).
4. Vérifie que l'URL obtenue permet de consulter l'application et de se connecter.
