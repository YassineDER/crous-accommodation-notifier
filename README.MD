# Crous Accommodation Notifier

Un bot Python intelligent qui surveille le site [Trouver un logement](https://trouverunlogement.lescrous.fr/) du Crous et vous notifie instantanément sur Telegram dès qu'un logement correspondant à vos critères est disponible.

## Fonctionnalités

- **Surveillance Automatisée** : Vérifie périodiquement la disponibilité des logements sur le site du Crous.
- **Notifications Telegram** : Recevez une alerte directe avec le lien du logement.
- **Support Multi-Naviguateurs** : Compatible avec **Google Chrome** et **Mozilla Firefox**.
- **Mode Sans Tête (Headless)** : Fonctionne en arrière-plan sans ouvrir de fenêtre (désactivable pour le débogage).
- **Filtres Avancés** :
  - **Prix Maximum** : Ne soyez notifié que pour les logements dans votre budget.
  - **Colocation** : Ciblez spécifiquement les colocations ou excluez-les.
- **Authentification Automatique** : Se connecte automatiquement avec vos identifiants MSE (MesServicesEtudiant).

## Pré-requis

- Python 3.12+
- [Poetry](https://python-poetry.org/) (Gestionnaire de dépendances)
- Un compte [MesServicesEtudiant](https://www.messervices.etudiant.gouv.fr/) valide.
- Un navigateur installé : Google Chrome ou Mozilla Firefox.

## Installation

1. **Cloner le dépôt** :
   ```bash
   git clone <URL_DU_REPO>
   cd crous-accommodation-notifier
   ```

2. **Installer les dépendances** :
   ```bash
   poetry install
   ```
   Cela va créer un environnement virtuel et installer toutes les librairies nécessaires (Selenium, Telepot, BeautifulSoup, etc.).

3. **Configuration de l'environnement** :
   Créez un fichier `.env` à la racine du projet (copiez `.env.template` s'il existe) et remplissez les variables suivantes :

   ```env
   # Identifiants MesServicesEtudiant
   MSE_EMAIL=votre_email@exemple.com
   MSE_PASSWORD=votre_mot_de_passe

   # Configuration Telegram
   TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz
   MY_TELEGRAM_ID=987654321
   
   # Intervalle entre chaque vérification (en secondes)
   POLL_INTERVAL_SECONDS=350
   ```

### Créer un Bot Telegram

1. Ouvrez Telegram et cherchez **@BotFather**.
2. Envoyez la commande `/newbot` et suivez les instructions pour créer un bot.
3. Vous recevrez un **Token** (ex: `123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11`). Collez-le dans `TELEGRAM_BOT_TOKEN`.
4. Pour trouver votre `MY_TELEGRAM_ID`, parlez au bot **@userinfobot** sur Telegram.

## Utilisation

Pour lancer le bot avec les paramètres par défaut (Headless Chrome, pas de filtre de prix, pas de colocations spécifiques) :

```bash
poetry run python main.py
```

Un script PowerShell est également fourni, dont l'execution est permanente tant que la session est ouverte. En cas de crash, le script redémarre automatiquement le bot Python.
  
Un cas d'usage typique serait d'exécuter le bot en arrière-plan sur un serveur ou une machine dédiée, afin de recevoir des notifications dans votre téléphone (appli Telegram requise bien sur) dès qu'un logement correspondant à vos critères est disponible.

### Options et Arguments

Vous pouvez personnaliser le comportement du bot avec des arguments en ligne de commande :

| Argument | Description | Défaut |
|----------|-------------|--------|
| `--no-headless` | Lance le navigateur avec une interface visible (utile pour le débogage). | `False` (Headless) |
| `--browser` | Choisir le navigateur à utiliser (`chrome` ou `firefox`). | `chrome` |
| `--max-price` | Fixe un prix maximum (loyer) pour les notifications. | `None` (Illimité) |
| `--is-colocative` | Si ajouté, le bot ne cherchera que les offres de **colocation**. | `False` |

### Exemples

**Chercher des logements à moins de 400€ :**
```bash
poetry run python main.py --max-price 400
```

**Chercher une colocation sans limite de prix :**
```bash
poetry run python main.py --is-colocative
```

**Mode débogage (voir le navigateur) sur Firefox :**
```bash
poetry run python main.py --no-headless --browser firefox
```

**Combinaison complète :**
```bash
poetry run python main.py --browser chrome --max-price 550 --is-colocative
```

## Configuration Avancée (Zone de recherche)

Actuellement, la zone de recherche est définie dans le code. 

1. Ouvrez le fichier `main.py`.
2. Cherchez la fonction `load_users_conf()`.
3. Modifiez la variable `bounds` ou l'URL `search_url` avec les coordonnées de votre zone cible (que vous pouvez obtenir en faisant une recherche sur le site du Crous et en regardant l'URL).

```python
def load_users_conf(...) -> List[UserConf]:
    # Exemple pour Lyon
    bounds = "4.679270004578094_45.940645781504905_5.063104843445282_45.5231871493864"
    return [
        UserConf(
            conf_title="Ma Recherche",
            telegram_id=settings.MY_TELEGRAM_ID,
            search_url=f"https://trouverunlogement.lescrous.fr/tools/42/search?bounds={bounds}",
            ignored_ids=[2755], # ID de logements à ignorer
            max_price=max_price,
            is_colocative=is_colocative,
        )
    ]
```

## Futur du projet 

Ceci est un fork personnel du projet original [crous-accommodation-notifier](https://github.com/SuperMuel/crous-accommodation-notifier). Le maintien du repo dépendra de mes besoins personnels. N'hésitez pas à contribuer ou à forker à votre tour si vous souhaitez ajouter des fonctionnalités spécifiques !
