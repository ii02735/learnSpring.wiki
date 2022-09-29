## Spring

Spring désigne un écosystème en Java permettant de simplifier et accélérer le développement de projets complexes.
Ce dépôt a pour objectif d'expliquer le fonctionnement, notamment à l'aide d'exemples de code repris de **Chad Derby**, depuis son [cours sur Udemy](https://www.udemy.com/course/spring-hibernate-tutorial/).

C'est un framework vraiment populaire qui est une alternative à J2EE pour produire des applications d'entreprise.

## Approche UML

Pour conceptualiser quelques exemples, nous nous appuierons sur une approche de **modélisation UML** via des *diagrammes de classes*.

Ces diagrammes ont été créés par PlantUML, cependant ils ne comportent pas toutes les normes de *UML2*.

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

- Définition d'une **association bi-directionnelle** entre 2 classes : chaque classe aura une référence **en attribut** de son homologue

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

- Définition d'une **association unidirectionnelle** entre 2 classes : uniquement une classe aura une référence **en attribut**, de son homologue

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

- Définition d'une **dépendance** d'une classe à une autre : lorsqu'un classe dépend d'une autre, parce qu'une instance est utilisée dans un paramètre.

   - Représentation en UML : 

  ![Classe basique](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/ii02735/learnSpring/main/UML/dependency-relation.iml)

   - Représentation en Java : 

```java

class Book {

}

class Author {
   
   public void setBook(Book book) {
       // ...
   }

}
```

- Définition d'une **généralisation** : lorsqu'une classe **reprend aussi les propriétés** d'une autre classe (héritage : **dépendance forte**)

  - Représentation en UML : 

  ![Classe basique](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/ii02735/learnSpring/main/UML/generalization-relation.iml)

  - Représentation en Java : 

```java
class Book { //pourrait-être abstraite ou pas, selon le besoin

}

class Magazine extends Book {

}  
```

- Définition d'une **implémentation** : lorsqu'une classe **établit des fonctionnalités communes** (interface : **dépendance faible**)

  - Représentation en UML : 

  ![Classe basique](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/ii02735/learnSpring/main/UML/implementation-relation.iml)

  - Représentation en Java : 

```java
interface Printable {}
class PDF implements Printable {}
class Picture implements Printable {}
```

- Défintion d'une aggrégation : lorsqu'une classe **peut posséder plusieurs instances d'une autre classe** de manière indépendante

  - Représentation en UML : 

  ![Classe basique](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/ii02735/learnSpring/main/UML/aggregation-relation.iml)

Si une voiture n'a plus de roues, **elle existe toujours**.

  - Représentation en Java : 

```java
class Car {
   
    private List<Wheel> wheels;

}

class Wheel {}
```

- Défintion d'une composition : lorsqu'une classe **est composé de plusieurs instances d'une autre classe**. 

  - Représentation en UML : 

  ![Classe basique](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/ii02735/learnSpring/main/UML/composition-relation.iml)

  - On a renseigné des cardinalités : 
    - 2 mains
    - 2 jambes
    - Une seule tête

Si un humain ne possède ni de jambes, ni de mains, ni de tête, il ne peut pas exister !

  - Représentation en Java : on peut représenter cela à l'aide de **classes internes** (d'après *Baeldung*). 

```java
class Human {
   
   private List<Hand> hands;
   private List<Leg> legs;
   private Head head;

   class Hand {}
   class Leg {}
   class Head {}

}
```