## Chapter 5 - Sorters and Orders!

### 1 - Comparator and lambda - Follow the line! 
I have created the java main class _Chapter5_ to illustrate examples of orders our team players. As you should know, sorting elements is useful in any system and the Java language can make this operation using two ways, and both use the _Collections.sort_ method. The first way is the candidate class to sort implements the _Comparable_ interface, so, in this case, the order of elements will respect always the same rule to sort. The second way is using a _Comparator_ interface where the sorts are needed, and we can create many _Comparator_ using different rules, making this use more flexible.
I decided to write the second way to sort the players first using the before Java 8 mode, and then, some variances of lambda expressions. 
```java
Comparator<Player> comparator = new Comparator<Player>() {
    @Override
    public int compare(Player p1, Player p2) {
        return p1.getName().compareTo(p2.getName());
    }
};
Collections.sort(team.getPlayers(), comparator);
```
Now let's turn this code using the lambda expression. But why? this answer is a peace of cake, because the _Comparator_ is a functional interface.
```java
Comparator<Player> comparatorLambda = (p1, p2) -> p1.getName().compareTo(p2.getName());
Collections.sort(team.getPlayers(), comparatorLambda);
```
As you have already seen in the previous chapthers, the famous one line code using the same idea. 
```java
Collections.sort(team.getPlayers(), (p1, p2) -> p1.getName().compareTo(p2.getName()));
```
### 2 - A new way using the default methods
The Java team decided to use the default methods logic to create a facility of order elements, they just created an implementation inside a _List_ interface called _sort_ where the call to _Collections.sort_ is not more our responsibility. Let's take advantage and write less code like below.
```java
team.getPlayers().sort((p1, p2) -> p1.getName().compareTo(p2.getName()));
```
### 3 - Comparator and its static methods
Unhappy with only creating default methods in interfaces, the Java team made some modifications in the heart of the interfaces and now is allowed create _static_ methods too. The _Comparator_ interface was updated to receive many kinds of statics methods with the purpose to make easier the sort functionalities.  One of this methods is the 'comparing' and it was used in the peace of code showed below. 
```java
Comparator<Player> comp = Comparator.comparing(p -> p.getName());
team.getPlayers().sort(comp);
```
Of course, and probably you are tired to know, the same code can be written using one line.  The _Comparator_ word is optional if you like to use _static import_, I prefer let explicited where the _comparing_ method comes. 
```java
team.getPlayers().sort(Comparator.comparing(p -> p.getName()));
```
The next lines show a new way to sorter classes who implement _Comparable_ interface like String class, first the before Java 8 way.   
```java
List<String> legends = Arrays.asList("Pelé", "Maradona", "Eusébio", "Garrincha");
Collections.sort(legendas);
```
Unfortunatelly the previows code is wrong using Java 8, and to solve this problem, the Java language now have methods to sort in the natural order(ascending) and th opposite order(descending). These methods belongs to _Comparator_ interface and both are statics. 

First a to z. 
```java
legends.sort(Comparator.naturalOrder());
```
And z to a.
```java
legends.sort(Comparator.reverseOrder());
```