# Spring

Spring désigne un écosystème en Java permettant de simplifier et accélérer le développement de projets complexes.
Ce dépôt a pour objectif d'expliquer le fonctionnement, notamment à l'aide d'exemples de code repris de **Chad Derby**, depuis son [cours sur Udemy](https://www.udemy.com/course/spring-hibernate-tutorial/).

## UML

Pour conceptualiser quelques exemples, nous nous appuierons sur la **modélisation UML** via des *diagrammes de classes*.

### Rappels

- Définition **d'un attribut** et **d'une méthode** au sein d'une classe

  - Représentation en UML : 

  ![Classe basique](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/ii02735/learnSpring/main/UML/class.iml)

  - Représentation en Java : 

```java
class Class {

   private String attribute;

   public void method() {
     //..
   }

}
```

- Définition d'une **relation bi-directionnelle** entre 2 classes : chaque classe aura une référence de son homologue

  - Représentation en UML :

  ![Classe basique](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/ii02735/learnSpring/main/UML/bi-directional-relation.iml)

  - Représentation en Java : 

```java
class Author {

   private Book book;

}

class Book {
   
   private String title;
   private Author author;
   
   public void borrow()
   {
     //..
   }
}
```

- Définition d'une **relation unidirectionnelle** entre 2 classes : uniquement une classe aura une référence de son homologue

  - Représentation en UML :

  ![Classe basique](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/ii02735/learnSpring/main/UML/uni-directional-relation.iml)

  - Représentation en Java : 

```java
class Author {

   private Book book;

}

class Book {
   
   private String title;
   // Pas d'attribut de type Author dans la classe Book

   public void borrow()
   {
     //..
   }
}
```

