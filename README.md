# 🎯 ANN - Fashion MNIST Classification

**Auteur :** Saad Bendahou  
**Projet :** Classification d'images de vêtements avec Réseaux de Neurones Artificiels

## 📋 Description

Ce projet implémente un système de classification d'images de vêtements utilisant un Réseau de Neurones Artificiels (ANN) sur le dataset Fashion MNIST. Le modèle est capable de classifier 10 catégories différentes d'articles de mode avec une précision élevée.

### Catégories classifiées
- T-shirt/top
- Pantalon
- Pullover
- Robe
- Manteau
- Sandale
- Chemise
- Baskets
- Sac
- Bottines

## 🚀 Fonctionnalités

- ✅ Classification multi-classes (10 catégories)
- ✅ Normalisation automatique des données
- ✅ Visualisation des prédictions
- ✅ Modèle pré-entraîné inclus
- ✅ Support script Python et notebook Jupyter

## 📁 Structure du Projet

```
ANN_FashionMNIST/
├── Lab_ANN.py                    # Script Python exécutable
├── Lab_ANN.ipynb                 # Notebook Jupyter interactif
├── tf_model_fashion_mnist.h5     # Modèle pré-entraîné
├── requirements.txt              # Dépendances Python
└── README.md                     # Documentation
```

## 🛠️ Installation

```bash
# Installer les dépendances
pip install -r requirements.txt
```

## 💻 Utilisation

### Version Script Python

```bash
python Lab_ANN.py
```

### Version Notebook Jupyter

```bash
jupyter notebook Lab_ANN.ipynb
```

## 📊 Résultats

Le modèle entraîne un réseau de neurones avec :
- **Architecture :** Flatten → Dense(128) → Dense(10)
- **Optimiseur :** Adam
- **Fonction de perte :** Sparse Categorical Crossentropy
- **Métrique :** Accuracy

## 🔧 Technologies Utilisées

- **TensorFlow/Keras** - Framework de deep learning
- **NumPy** - Calculs numériques
- **Matplotlib** - Visualisation des résultats

## 📝 Notes

- Le dataset Fashion MNIST est téléchargé automatiquement lors de l'exécution
- Le modèle peut être sauvegardé et réutilisé pour des prédictions futures
- Les visualisations montrent les prédictions correctes (bleu) et incorrectes (rouge)

---

**Développé par Saad Bendahou** | Projet académique Deep Learning
