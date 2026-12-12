# AI-RESEAUX-NEURAL-NETWORK-Plant-Disease-Detection-
## Description

Ce projet met en place un système de **détection des maladies des plantes à partir d'une photo de feuille**,
basé sur des réseaux de neurones convolutifs (CNN).

Il utilise le jeu de données **PlantVillage** et se concentre sur **15 classes** :
10 pour la tomate, 3 pour la pomme de terre et 2 pour le poivron (plantes saines ou atteintes de maladies
comme le mildiou, l'alternariose, la tache bactérienne ou le virus de la mosaïque).

### Démarche

1. **Préparation des données** : sélection des 15 classes, redimensionnement des images (128×128),
   vérification de la distribution des classes.
2. **Séparation stratifiée** : 70 % entraînement, 15 % validation, 15 % test.
3. **Custom CNN** : un réseau construit de zéro (3 blocs Conv2D + MaxPooling, Dropout),
   avec augmentation de données (retournement, rotation, zoom).
4. **Transfer Learning** : ResNet50 et EfficientNetB2 pré-entraînés sur ImageNet, modèle de base gelé,
   seule la dernière couche est entraînée.
5. **Fine-tuning** : dégel des 30 dernières couches avec un très petit learning rate (1e-5),
   couches BatchNormalization laissées gelées.
6. **Évaluation** : comparaison des trois modèles sur le jeu de validation (accuracy, F1 macro, temps),
   puis test final du meilleur modèle (rapport de classification par classe et matrice de confusion).
7. **Prédiction** : script permettant de tester une nouvelle image et d'afficher les 3 classes les plus probables.

### Choix techniques

- Le jeu de **test n'est utilisé qu'une seule fois**, après le choix du meilleur modèle sur la validation.
- Pour limiter le temps de calcul, un **sous-ensemble équilibré de 500 images** est utilisé par défaut ;
  les résultats sont donc indicatifs (paramètres `TOTAL_IMAGES` et `IMG_SIZE` modifiables).
- Le projet fonctionne sur **Google Colab** (notebook avec Google Drive) et sur **ordinateur** (script Python).

### Technologies

Python · TensorFlow / Keras · TensorFlow Datasets · scikit-learn · pandas · matplotlib


<img width="2080" height="1170" alt="image" src="https://github.com/user-attachments/assets/9ea8a669-c630-4355-a173-7ec24c13351a" />
