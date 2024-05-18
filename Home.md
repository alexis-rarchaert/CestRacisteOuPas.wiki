# API de Classification de Termes

Bienvenue sur une API de classification de termes. Cette API permet de classifier des termes comme étant raciste ou non.

## Auteur

- **Nom**: Alexis RARCHAERT
- **Email**: [bonjour@alexis-rarchaert.fr](mailto:bonjour@alexis-rarchaert.fr)
- **Site Web**: [alexis-rarchaert.fr](https://alexis-rarchaert.fr)

## Fonctionnalités

- **getSentiment**
  - **Description**: Permet de classifier (raciste ou non)
  - **Méthode**: GET
  - **Endpoint**: `/getSentiment/:text`
  - **Réponse**: 
``
{
     "text":"Les gens sont tous méchants",
     "classification":"raciste"
}
``

## Exemple d'utilisation

```
curl https://api.cestracisteoupas.alexis-rarchaert.fr/getSentiment/Les%20gens%20sont%20tous%20méchants
```

## Installation

1. Cloner ce dépôt.
2. Installer les dépendances avec npm install.
3. Exécuter l'application avec node <nom_du_fichier>.
4. L'application sera disponible sur http://localhost:3002/.

## Contribuer

1. Forker le dépôt.
2. Créer une branche (git checkout -b feature/nouvelle-fonctionnalite).
3. Commiter les changements (git commit -am 'Ajouter une nouvelle fonctionnalité').
4. Pousser la branche (git push origin feature/nouvelle-fonctionnalite).
5. Créer une Pull Request.