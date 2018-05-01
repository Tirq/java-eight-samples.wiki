## Chapter 6 - Method References - Flexible! 

### 1 - Meeting method references

As we have seen in the previous chapters, the _Lambda Expressions_ can be used together with _Functional Interfaces_. With the __Lambda Expressions_ we have already a lot of benefits, like cleaner and less code, but the Java team decided to cleaner, even more, the syntax and create a new functionality called _Method Reference_. I have created a java main class named _Chapter6_ to write some codes and explain details of _Method References_. And the first lines show how to print the player names of a team starting with _Lambda_ way.
```java
Team team = Team.getImmutableTeam();
team.getPlayers().forEach(p -> p.printName());
```  
And then using the _Method References_ way:  
```java
team.getPlayers().forEach(Player::printName);
```  
It's just easier another way to get the same result, and this is possible because like the _Lambda Expressions_, the _Method References_ is handled by the compiler as a _Functional Interface_. 
### 2 - Using Method References to sort
If we use the _Method References_ instead of _Lambda Expressions_ to sort, we are reaching a level with more elegant code. For example, to sort a team with the name of the players, we must do like the code below.
```java
team.getPlayers().sort(Comparator.comparing(Player::getName));
```
And if we want to turn this operation more complex and order using the number of the players too, we can call the _thenComparing_ method or its variances like _thenComparingInt_.
```java
team.getPlayers().sort(Comparator.comparing(Player::getName)
                                 .thenComparingInt(Player::getNumber));
```
So far so good, but we can let improve this code and solve the feared _nullPointerException_, putting the player names like null in the first on the list using the _nullsFirst_ or _nullsLast_ to make the opposite. 
```java
team.getPlayers().sort(Comparator.nullsFirst(Comparator.comparing(Player::getName)));
``` 
Also, we can put the list using the inverse order using the _reversed_ method. 
```java
team.getPlayers().sort(Comparator.comparing(Player::getName).reversed());
```
### 3 - Using Method References in instance methods
We can also, call a method in an instance of player. Like shown in the below code.
```java
Player seedorf = new Player("Clarence Seedorf");
Runnable r = seedorf::printName;
r.run();
```
### 4 - Using Method References to Constructor Reference
We can use _Method References_ to handle object constructors, this operation is called to _Contructor Reference_. We need use this functionality with _Functional Interfaces_, so I decided to use in my Java main class, an interface called _Supplier_. But don't worry, it's easy to understand.
```java
Supplier<Player> supplier = Player::new;
Player player = supplier.get();
```
I some cases, we need pass one or more arguments to the constructor. In the next line, I wrote a constructor who receives the name, using the interface called _Function_.
```java
Function<String, Player> function = Player::new;
Player cr7 = function.apply("Cristiano Ronaldo");
```
If we need pass two arguments, easy peasy. The Java team created an interface named _BiFunction_ for these cases. If you need more then two arguments, so, you will create your own functional interface to deal these situations.
```java
BiFunction<String,Integer,  Player> biFunction = Player::new;
Player m10 = biFunction.apply("Leonel Messi", 10);
```
### 5 - Using Method References to another case
The power of _Method Reference_ is big and can use for many purposes, for example, work with _static methods_. Below you can see the three last peaces of code from _Chapter6_ using the static method _Math.max_. The first peace of code is an example without worries about autoboxing. 
```java
BiFunction<Integer, Integer, Integer> max = Math::max;
System.out.println(max.apply(100, 50));
```
The second peace of code is thinking about the autoboxing of return from a method. 
```java
ToIntBiFunction<Integer,Integer> max1 = Math::max;
System.out.println(max1.applyAsInt(10, 5));
```
The last is more professional because in this case, we are thinking about every autoboxing (three in this case) from this operation and not only the return like before. 
```java
IntBinaryOperator max2 = Math::max;
System.out.println(max2.applyAsInt(10, 5));
```
Well, I decided wrote a _Method Reference_ to finish this chapter.
```java
Chaper6::end
``` 
But do not forget to include the _Functional Interface_.