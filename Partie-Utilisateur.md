# Accueil

![Page d'accueil](https://raw.githubusercontent.com/Nahay/Assets/master/Mando/Client/Accueil_connecte.png)

<br/>

# Connexion

![Connexion](https://raw.githubusercontent.com/Nahay/Assets/master/Mando/Client/Connexion.png)

C'est dans ce panel Connexion que l'utlisateur sera invité à se connecté.

<br/>

# Inscription

![Inscription](https://raw.githubusercontent.com/Nahay/Assets/master/Mando/Client/Inscription.png)

Le panel Inscrpition va permettre de se créer un compte utilisateur.

Le nom d'utilisateur devra être unique.

⚠️  Un compte admin se crée via la base de données, car un compte créé aura l'attribut 'isAdmin' à 0.

<br/>

# Profil

![Profil](https://raw.githubusercontent.com/Nahay/Assets/master/Mando/Client/Profil.png)

Le panel Profil permet de consulter ses informations ainsi que son historique de commande.

Pour chaque commande on peut voir sa date de réalisation et son total.

<br/>

# Produits

![Produits](https://raw.githubusercontent.com/Nahay/Assets/master/Mando/Client/Produits.png)

Le panel Produits se compose d'une comboBox qui va afficher la liste de tous les articles existants, ainsi que d'une textBox qui va permettre de saisir la quantité souhaitée de l'article en question.

Si le produit existe déjà dans le panier, la quantité saisie sera ajoutée à la quantité existante. Autrement, l'article est ajouté au panier.

<br/>

# Commander

![Commander](https://raw.githubusercontent.com/Nahay/Assets/master/Mando/Client/Commander.png)

Le panel Commander se compose d'une listBox affichant les articles que l'uilisateur a ajouté dans le panier.

Il est possible d'ajouter ou retirer un article en cliquant sur l'article en question puis sur le bouton - ou +.

Il est impossible de passer commande si le panier est vide.

<br/>

## Commande effectuée

![Commande Effectuée](https://raw.githubusercontent.com/Nahay/Assets/master/Mando/Client/Commande_effectuee.png)

Lorsqu'une commande est effectuée, une messageBox apparait et affiche le total de la commande.

La commande est ajoutée à la base de donnée et est affichée dans la liste des commandes de l'utilisateur sur son profil.