# **Rapport de Projet \- PoketraFinday**

## **Examen Final Machine Learning & Data Science**

Réalisé au sein de ISPM - Madagascar (www.ispm-edu.com)

### **1\. Informations sur le Groupe**

Merci de lister tous les membres de l'équipe ayant participé au Hackathon.

#### Membre 1 : 
* nom : RAMINOMIANDRISOA 
* prénom(s) : Harivony
* classe : IGGLIA5
* numéro : 04
* rôle : développeur

#### Membre 2 : 
* nom : RANDRIANARIVOSON
* prénom(s) : Niaiko Sarobidy
* classe : IGGLIA5
* numéro : 10
* rôle : présentatrice

#### Membre 3 : 
* nom : RAKOTONIRINA 
* prénom(s) : Billy Junior Henintsoa
* classe : IGGLIA5
* numéro : 47
* rôle : analyste

#### Membre 4 : 
* nom : GASTON
* prénom(s) : Stanley
* classe : IGGLIA5
* numéro : 02
* rôle : développeur

#### Membre 5 : 
* nom : RAKOTOMAMONJY
* prénom(s) : Fifalina Mickael
* classe : IGGLIA5
* numéro : 22
* rôle : analyste

#### Membre 6 : 
* nom : RAZAFITSALAMA
* prénom(s) : Fanilo Herivonjy
* classe : ESIIA5
* numéro : 11
* rôle : analyste

#### Membre 7 : 
* nom : 
* prénom(s) :
* classe : 
* numéro : 
* rôle : *(développeur, analyste, présentateur, ...)*

### **2\. Résumé du Travail**

Problématique : 
Le département de sécurité de PoketraFinday fait face à un problème critique de détection de transactions frauduleuses, confronté à la nature fortement déséquilibrée des données. La non-résolution de ce problème entraîne des pertes financières directes significatives et une érosion potentielle de la confiance des utilisateurs, rendant la mise en place d'un système de détection robuste indispensable.

Méthodologie Adoptée :
Notre approche a débuté par une analyse exploratoire des données (EDA) pour comprendre la distribution de la cible et des caractéristiques. Le pré-traitement a inclus l'imputation des valeurs manquantes, la standardisation des variables numériques et un encodage par cible (Target Encoding) pour les caractéristiques catégorielles comme le type de transaction et l'identifiant client. 
Nous avons comparé plusieurs modèles (Régression Logistique en baseline, RandomForest avec SMOTE, et XGBoost) en mettant l'accent sur les stratégies de gestion des classes déséquilibrées (class_weight='balanced', SMOTE, scale_pos_weight). La stratégie de validation a reposé sur un split stratifié et l'optimisation du F1-Score via RandomizedSearchCV avec StratifiedKFold et une recherche du meilleur seuil de classification.

Résultats Obtenus : 
Le modèle XGBoost tuned a obtenu le meilleur F1-Score de 0.7222 sur le jeu de validation. Une découverte clé de notre analyse est que le type de transaction (notamment TRANSFER) est de loin la caractéristique la plus discriminante pour la détection de la fraude, suivie par l'identifiant client, avec une importance significative après l'application du Target Encoding.

Mots-clés : 
Fraude, Données Déséquilibrées, XGBoost, Target Encoding, F1-Score.

### **3\. Contenu du Repository**

Voici la liste des fichiers et liens importants pour évaluer notre travail :

* **notebook.ipynb** : Le code complet (EDA, Preprocessing, Modélisation) avec commentaires.  
* **submission.csv** : Nos prédictions sur le fichier test.csv.  
* **readme.md** : Ce présent rapport.  
* *(Ajoutez ici d'autres fichiers si nécessaire, ex: requirements.txt)*

**🔗 Liens Utiles :**

* [**LIEN VERS LA VIDÉO DE PRÉSENTATION** (Google Drive / YouTube)](https://www.youtube.com/)  
* [Lien vers d'autres ressources (Optionnel)](https://www.google.com/)

### **4\. Réponses aux Questions d'Analyse**

*Répondez de manière précise aux questions posées dans le sujet. Utilisez des chiffres ou des références à vos graphiques pour justifier vos réponses.*

**Q1. Pourquoi on utilise F1-Score au lieu de accuracy ?**

On utilise le F1-Score au lieu de l’accuracy car les données sont déséquilibrées. L’accuracy peut donner une bonne performance même si le modèle se trompe presque toujours sur une classe rare. Le F1-Score, lui, combine la précision et le recall, ce qui permet d’évaluer correctement la capacité du modèle à détecter les vrais positifs tout en limitant les erreurs. C’est donc une mesure plus fiable pour juger la qualité réelle d’un modèle dans les situations où l’accuracy serait trompeuse.

**Q2. Qu'est ce qui est plus grave ici, les Faux Positifs ou les Faux Négatifs ?**

Ici le plus grave est le Faux Negatifs car c'est une fraude et il suppose que ça ne l'est pas, ici on a eu 41 FN

**Q3. Stratégie de Modélisation : Quelles nouvelles variables (Feature Engineering) ont le plus amélioré votre modèle par rapport à la Baseline ?**

Les nouvelles variables qui ont le plus amélioré le modèle par rapport à une baseline sont clairement les caractéristiques type et customer_id après application du Target Encoding. Le type de transaction, en particulier, est de loin la variable la plus discriminante pour la détection de la fraude dans ce modèle. Bien que la Régression Logistique ait déjà bénéficié de ces features, la puissance de l'XGBoost a permis d'exploiter bien mieux cette information, faisant passer le F1-score de 0.2063 (pour la régression logistique) à 0.7222 (pour l'XGBoost tuné).

**Q4. Enoncez tous les types de fraudes que vous avez décelé lors de votre analyse**

Transfert = 527
Payement = 27
cashout = 21
Débit = 20

**Q5. Selon vous, quelle décision prendre si une transaction *en cours* est détectée comme *fraude* par le modèle ?**
Mise en attente et vérification supplémentaire:

Si le score de fraude est modéré ou si la transaction est inhabituelle mais pas manifestement frauduleuse.
Actions possibles: Envoyer une alerte au client (par SMS, e-mail, notification in-app) pour qu'il confirme l'authenticité de la transaction, contacter le client directement par téléphone, ou demander une authentification forte (comme un code envoyé par SMS).
Avantages: Réduit les faux positifs (par validation) tout en offrant une protection.
Inconvénients: Introduit un délai et une friction pour le client.

### **5\. Bibliographie**
*(si vous avez des livres, liens ou articles qui vous ont servi dans ce travail)*