# 🐍 Snake Game

Un jeu classique du serpent développé en HTML, CSS et JavaScript pur.

## 🎮 Comment jouer

1. Ouvrez le fichier `index.html` dans votre navigateur web
2. Cliquez sur le bouton "Démarrer" ou appuyez sur n'importe quelle flèche directionnelle pour commencer
3. Utilisez les flèches du clavier pour diriger le serpent :
   - ⬆️ Flèche Haut : Aller vers le haut
   - ⬇️ Flèche Bas : Aller vers le bas
   - ⬅️ Flèche Gauche : Aller vers la gauche
   - ➡️ Flèche Droite : Aller vers la droite
   - Espace : Mettre en pause / Reprendre

## 🎯 Règles du jeu

- Mangez la nourriture rouge pour grandir et gagner des points
- Chaque nourriture vous rapporte 10 points
- Le jeu devient plus rapide tous les 50 points
- Ne touchez pas les murs
- Ne vous mordez pas la queue
- Votre meilleur score est sauvegardé automatiquement

## 🚀 Démarrage rapide

```bash
# Clonez le dépôt
git clone <url-du-repo>

# Ouvrez simplement index.html dans votre navigateur
# Ou utilisez un serveur local
python -m http.server 8000
# Puis ouvrez http://localhost:8000
```

## 📁 Structure du projet

```
app_tutorial/
├── index.html      # Structure HTML du jeu
├── style.css       # Styles et design
├── game.js         # Logique du jeu
└── README.md       # Ce fichier
```

## 🎨 Fonctionnalités

- Interface utilisateur moderne et responsive
- Système de score avec sauvegarde du meilleur score
- Vitesse progressive qui augmente avec le score
- Animations fluides et graphismes colorés
- Contrôles au clavier intuitifs
- Boutons de démarrage, pause et redémarrage

## 🛠️ Technologies utilisées

- HTML5 Canvas pour le rendu graphique
- CSS3 pour le design moderne
- JavaScript vanilla (pas de dépendances)
- LocalStorage pour la sauvegarde du meilleur score

Bon jeu ! 🎮