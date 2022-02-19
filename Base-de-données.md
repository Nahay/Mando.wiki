# MEA

![Page d'accueil](https://raw.githubusercontent.com/Nahay/Assets/master/Mando/MEA.png)

<br/>

# Script

```sql
CREATE TABLE  Article  (
   id  INTEGER NOT NULL PRIMARY KEY IDENTITY,
   libelle  VARCHAR(25) NOT NULL,
   prixVente  FLOAT NOT NULL,
) 

CREATE TABLE  Utilisateur  (
    id INTEGER NOT NULL IDENTITY PRIMARY KEY, 
    pseudo  VARCHAR(25) NOT NULL,
    mdp varbinary(max) NOT NULL,
    nom  VARCHAR(25) NOT NULL,
    prenom  VARCHAR(20),
    isAdmin INTEGER NOT NULL
)

CREATE TABLE  Commande  (
   id INTEGER NOT NULL IDENTITY PRIMARY KEY,
   dateC  DATETIME NOT NULL,
   total  DOUBLE PRECISION NOT NULL,
   idClient  INTEGER references Utilisateur
)

CREATE TABLE  LigneCmd  (
   idCommande INTEGER NOT NULL references Commande, 
   idArticle INTEGER NOT NULL references Article,
   quantite  INTEGER NOT NULL,
  PRIMARY KEY ( idCommande ,  idArticle )
)
```