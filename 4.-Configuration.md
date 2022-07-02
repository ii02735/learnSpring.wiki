Les différents projets ont été construits et lancés sur la configuration suivante : 

- OS : **Linux / Ubuntu 20.04**
- JDK : **v11**
- IDE : **Eclipse**

## Eclipse

Dans un premier temps, il a fallu **ajouter les dépendances de Spring manuellement** dans la configuration de projets sous Eclipse.

Pour ce faire : 

0. Créer un dossier `libs` à l'intérieur du projet JAVA sous Eclipse

1. Télécharger le dossier [spring-5.3.9-dist.zip](https://repo.spring.io/artifactory/libs-release/org/springframework/spring/5.3.9/spring-5.3.9-dist.zip). 

**Remarque** : la version de spring peut changer, on s'est basé ici sur la version **5.3.9**, car il s'agit de la dernière version au moment où ce dépôt a été créé.

2. Décompresser l'archive ZIP

3. Copier les **fichiers JAR** du dossier compressé se trouvant dans le sous-dossier `libs` pour ensuite les envoyer dans le dossier `libs` du projet JAVA