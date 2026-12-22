# Automatisation d'API REST (CLM & LEM) en Python

Collection de scripts et notebooks Python conçus pour automatiser les opérations courantes et les traitements de masse sur des plateformes de gestion juridique (Contract Lifecycle Management & Legal Entity Management) via leurs API REST.

## Fonctionnalités principales

### 1. Authentification & Sécurité
* **Gestion des jetons d'accès** : génération et rafraîchissement automatisé des tokens Bearer (`0. Connection token refresh.ipynb`).

### 2. Module CLM (Gestion des contrats)
* **Extraction de référentiels (`GET`)** : récupération complète des types d'attributs et des listes d'énumérations pour le mappage de données (`extraction_dilitrust_attributes_enums.ipynb`).
* **Gestion d'arborescence (`GET` / `MOVE`)** : listage récursif des identifiants de dossiers et déplacement en masse piloté par fichier Excel (`FOLDERS_moveFolders`).
* **Relations contractuelles** : reconstruction des liens entre contrats parents/avenants (`liens_des_contrats.ipynb`).

### 3. Module LEM (Entités juridiques, Mandats & Actionnariat)
* **Sociétés & Personnes physiques (`GET` / `PUT`)** : audit des champs disponibles et mise à jour en lot des fiches entités et individus à partir de templates Excel dédiés.
* **Actionnariat (`Operations` / `Transactions`)** : import et traitement tout-en-un des mouvements et transactions de titres via modèle structuré.
* **Mandats (`DELETE`)** : suppression contrôlée en masse de mandats obsolètes.

## Prérequis & Installation

```bash
pip install requests pandas openpyxl jupyter
```

1. Dupliquez un modèle Excel (`.xlsx`) présent dans les sous-dossiers concernés et renseignez vos identifiants/valeurs.
2. Configurez vos variables d'environnement ou identifiants d'API dans le notebook de connexion.
3. Exécutez les cellules séquentiellement.
