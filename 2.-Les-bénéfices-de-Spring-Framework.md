# Les objectifs de Spring

Spring a pour objectif de simplifier le développement applicatif en Java à l'aide des points suivants : 

- Un développement allégé grâce aux POJO (*Plain Old Java Objects*) qui sont des classes Java basiques

- *L'injection de dépendances* pour promouvoir un **couplage faible**

- *Une programmation déclarative* à partir de *l'AOP* (Aspect Oriented Programming : **Programmation Orientée Aspect**)

- Une réduction *du code passe-partout* (*boilerplate code*, cela consiste à répéter des lignes de code à différents endroits, sans qu'ils soient mis à jour)

# Les couches de Spring

Le framework Spring est composé en différentes couches : 

- *Le Core Container* (le conteneur noyau) qui a pour objectif de gérer la création de *Beans*, il *s'agit du **fonctionnement cœur*** du framework Spring. Deux éléments le composant sont importants : 
   - Le *Contexte* qui joue le rôle de container et garde en mémoire les différents *Beans* créés.
   - *SpEL*, qui est un langage de Spring (*Spring Expression Language*)

- *AOP* qui permet d'ajouter des services hors-métiers mais essentiels pour certaines briques de notre application : 
   - Le ***logging*** (journalisation)
   - La **sécurité** de notre infrastructure
   - Les **transactions**
   - ...

- La **couche d'accès aux données** (*Data Access Layer*) pour gérer les données persistantes depuis une base de données à l'aide différents outils : 

   - **JDBC** qui contient des méthodes utilitaires (*helpers*) pour effectuer des opérations sur une base de données
   - Un **ORM** qui est une **abstraction** des opérations réalisées sur une base de données pour réduire le code
   - **JMS** (*Java Message Service*) qui permet d'envoyer des *messages* à une *queue* / file de manière asynchrone afin de créer une communication entre différents briques de l'application
   - **Un gestionnaire de transactions**

- La **couche Web**, dont s'appuie le framework *Spring MVC* afin d'effectuer des développements relatifs à du Web avec des outils comme : 
   
   - Les *Servlets*
   - Les *WebSockets*
   - Les *Portlets*
   - ...

- La **couche de test** qui permet d'effectuer des tests logiciels pour son application (unitaires, intégration, *mocks*...)
