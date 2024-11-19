Ce modèle représente une base de données pour un système de gestion de candidature et de votes dans une élection étudiante. Voici une explication de chaque table et des relations entre elles :
1. **Etudiant** : Cette table contient les informations de chaque étudiant inscrit dans le système.

* Attributs :
* * `id`: Identifiant unique de l'étudiant.
* * `matricule`: Matricule de l'étudiant (numéro d'inscription).
* * `pwd`: Mot de passe de l'étudiant (probablement pour l'authentification).
* * `nom`: Nom de famille de l'étudiant.
* * `postnom`: Post-nom de l'étudiant.
* * `prenom`: Prénom de l'étudiant.
2. **Candidature** : Cette table représente les candidatures des étudiants pour un poste spécifique.

* Attributs :
* * `id`: Identifiant unique de la candidature.
* * `dateCandidature`: Date à laquelle l'étudiant a soumis sa candidature.

**Relations :**
Il y a une relation vers la table Etudiant, indiquant qu'une candidature est associée à un étudiant spécifique.
Elle est aussi liée à la table Poste, pour indiquer à quel poste l'étudiant candidate.

3. Poste : Cette table contient les postes disponibles pour lesquels les étudiants peuvent candidater.

* Attributs :
* `id`: Identifiant unique du poste.
* * `description`: Description du poste (nom ou rôle du poste).

4. Votes : Cette table représente les votes enregistrés pour chaque candidature.

* Attributs :
* * `id`: Identifiant unique du vote.
* * `dateHeure`: Date et heure du vote.

**Relations :**
Elle est liée à la table Etudiant, indiquant quel étudiant a effectué le vote.
Elle est également reliée à la table Candidature, pour indiquer pour quelle candidature le vote a été exprimé.
Résumé des relations
Etudiant ↔ Candidature : Un étudiant peut soumettre plusieurs candidatures, mais chaque candidature est liée à un seul étudiant.
Candidature ↔ Poste : Un poste peut avoir plusieurs candidatures, mais chaque candidature est liée à un seul poste.
Etudiant ↔ Votes ↔ Candidature : Un étudiant peut voter pour plusieurs candidatures, et chaque vote est lié à un étudiant et à une candidature spécifique.
Ce modèle est conçu pour un système de vote où les étudiants peuvent se porter candidats pour divers postes et voter pour leurs pairs.


![](https://s3.hedgedoc.org/hd1-demo/uploads/76062b8d-d4d5-4a
![screenshot-app_diagrams_net-2024_11_13-11_06_56](https://github.com/user-attachments/assets/f62d2ece-072d-46fc-9dd8-acb9da607af0)
3e-803b-617e3e042025.png)

# CODE SQL
```
CREATE DATABASE vote_uac;
USE vote_uac;

CREATE TABLE etudiant(id INT PRIMARY KEY, matricule TEXT, pwd TEXT, nom TEXT, postnom TEXT, prenom TEXT);

CREATE TABLE poste(id INT PRIMARY KEY, description TEXT);

CREATE TABLE candidature(id INT PRIMARY KEY, dateCandidature date, idEtudiant INT, idPoste INT, FOREIGN KEY(idEtudiant) REFERENCES etudiant(id), FOREIGN KEY(idPoste) REFERENCES poste(id));

CREATE TABLE vote(id INT PRIMARY KEY, dateHeure DATETIME, idEtudiant INT, idCandidature INT, FOREIGN KEY(idEtudiant) REFERENCES etudiant(id), FOREIGN KEY(idCandidature) REFERENCES candidature(id));

INSERT INTO etudiant(id , matricule , pwd , nom , postnom , prenom ) VALUES(1,"geniInfo52021","1234","Daniel","Envi","Nobel");
```