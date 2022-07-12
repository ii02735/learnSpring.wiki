# 8. Scopes et cycles de vies des Beans

## Contexte

Les beans de Spring (POJO instanciés et prêts à être utilisés au sein d'un container), disposent **d'un scope / portée** et d'un cycle de vie. Ces deux concepts sont configurables en fonction du besoin

## Le scope / portée

Lorsqu'un on utilise une Bean, cette dernière est en réalité un **singleton** en matière de portée par défaut.

### Singleton (par défaut)

Pour rappel, un singleton fait référence à une restriction d'une **classe à un seul objet**.
Autrement dit, soit `coach1` et `coach2` : 

```java
Coach coach1 = context.getBean("coach",Coach.class);
Coach coach2 = context.getBean("coach",Coach.class);
```
Font référence **à la même instance !**

#### Cas d'usage

Il est pratique d'utiliser un singleton, si on a affaire à un instance d'objet **sans état** (sans mutation d'attribut).

Comme évoqué ci-dessus, les beans ont ce scope par défaut. Toutefois, il est possible de le préciser au sein de la configuration XML de l'application via l'attribut `scope` : 

```xml
<!-- appplicationContext.xml -->
<bean id="coach" class="com.ii02735.springdemo.TrackCoach" scope="singleton" />
```