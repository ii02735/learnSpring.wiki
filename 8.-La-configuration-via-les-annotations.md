Jusqu'ici nous avons étudié la configuration du moteur de Spring (le container de beans) à l'aide **d'un fichier XML**.

Il existe cependant 2 autres méthodes pour procéder à cela : 

- Les annotations Java

- Du code Java

Nous commencerons par les annotations

# Les annotations Java

Les annotations jouent le rôle de **métadonnée descriptive** pour certains éléments dans notre code.
Ces éléments sont lus à la compilation du code pour pouvoir ensuite appliquer le comportement souhaité.

Un exemple classique, lorsqu'on souhaite **écraser une méthode** : 

```java
@Override
public String getDailyWorkout() {
   return "overrided daily workout";
}
```

Le compilateur saura qu'on a souhaité ici écraser la méthode `getDailyWorkout`.

## Les avantages des annotations

- Contrairement à XML, les annotations ne sont pas verbeuses

- Il est possible de **configurer des beans** à l'aide d'annotations

- Les annotations minimisent / peuvent alléger la configuration XML s'il ne s'agit pas de beans complexes

## Fonctionnement

À chaque utilisation d'annotations reconnues par Spring, le framework va scanner les classes Java, et enregistrer celles qui en possèdent, au sein du container Spring.

Il s'agit en réalité d'une fonctionnalité **hybride entre *le fichier XML de contexte d'application de Spring* et des *annotations Java***. 

## Activer le scan

L'activation du scan permettra à Spring de déterminer les classes qui doivent être lues pour ensuite être enregistrés dans le container.
Pour se faire, il faut renseigner à la configuration XML, le package contenant les classes qui devront être analysées : 

```xml
<!-- applicationContext.xml -->
<beans ...>

     <context:component-scan base-package="com.ii02735.springdemo"/>

</beans>
```

### Déclarer un bean avec l'annotation @Component

Pour déclarer une bean sur un POJO, on se sert de l'annotation `@Component`, renseigné avec **l'identifiant de la bean** : 

```java
@Component("tennisCoach")
public class TennisCoach implements Coach {
   //...
}
```

### Utiliser la bean

Pour utiliser la bean, cela ne change pas, on invoque la bean depuis la méthode `getBean` de notre contexte.

```java
ClassPathXmlApplicationContext = new ClassPathXmlApplicationContext("applicationContext.xml");
Coach coach = context.getBean("tennisCoach", Coach.class);
```

#### L'identifiant par défaut d'une bean

Il n'est pas obligé pas de spécifier **un identifiant en argument** pour déclarer une Bean via `@Component`.
Par défaut, Spring va nommer notre bean en se servant **du nom de la classe, en commençant par une *minuscule***.

**Exemple :** soit une POJO `BasketCoach` avec `@Component` pour l'intégrer dans notre container Spring. Par défaut, Spring identifiera en tant que bean par **basketCoach**.