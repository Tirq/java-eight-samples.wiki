## Chapter 2 - Hello lambda - here is from the earth! 

### 1 - Creating entities 

First of all, I have created a new entity named 'Player' with three attributes: name, number, and captain, to represent a soccer player in the real world. The @Data and @AllArgsConstructor annotations are part of Lombok project, that is used to easier build an entity, with this, I don't need to write the boilerplate code (getters/setters/constructors/toString/equalsAndHashCode). 
```java
@Data
@AllArgsConstructor
public class Player {
    private String name;
    private int number;
    private boolean captain;
    
    public void printName() {
        System.out.println("The player name is: " + name);
    }
```  
Then I have created another new entity named 'Team' to join players and return then in two ways: 
* a mutable team where is permit modify players. 
* an immutable team where is forbidden change the players.
```java
public class Team {
    private List<Player> players;
    public static Team getImmutableTeam() {
        Player p1 = new Player("Marcelo Grohe", 1, false);
	Player p3 = new Player("Pedro Geromel", 3, true);
	Player p4 = new Player("Walter Kanneman", 4, false);
	return new Team(Arrays.asList(p1, p3, p4));
    }
    public static Team getMutableTeam() {
        Player p29 = new Player("Arthur", 29, false);
	Player p7 = new Player("Luan", 7, true);
	Player p11 = new Player("Everton", 11, false);
	List<Player> players = new ArrayList<>();
	players.add(p29);
	players.add(p7);
	players.add(p11);
	return new Team(players);
    }
```
### 2 - Using loops in the old and new way starting with the lambda concepts. 

After to give life from the entities, I have created a main class named 'Chapter2' to illustrate the first concepts inside lambda using java and iterating inside players from a team to print their names. 
The main method starts instantiating a new team.
```java
Team team = Team.getImmutableTeam();
```
Then, the next step was to show how the loop was made before the Java 8, of course, we have other ways to do this functionality, but the explanation way is the easiest, at least for me.
```java
for (Player p : team.getPlayers()) {
    p.printName();
}
``` 
Until here, more from the same, the old school... So, at this moment, we really started the Java 8 concepts, and the beginning was made using the new List method called 'forEach'. The **forEach** method receive an **java.util.function.Consumer** that is a new single default method interface from Java 8.
The first use of forEach was using a 'ShowerPlayer' class. This class implements a Consumer interface and implements the single method. For this case, we are printing the name of a player.  
```java
public class ShowerPlayer implements Consumer<Player> {
    @Override
    public void accept(Player p) {
        p.printName();
    }
```
The use of the new Consumer class was showed like below.
```java
team.getPlayers().forEach(new ShowerPlayer());
```
Another alternative can be done using anonymous classes,avoiding create the 'ShowerPlayer' class.
```java
team.getPlayers().forEach(new Consumer<Player>() {
			  @Override
			  public void accept(Player p) {
			      p.printName();
			  } });
```
The previews implementations made the code too bored and so big. To resolve this subject,the java team created news commands and ways to write code, **using lambda, that in the easy words, the meaning is the easiest way to implement an single method interface.** The Consumer showed before is a good example of it. So the code below makes real the first lambda commands to print player. 
```java
Consumer<Player> shower = p -> p.printName();
team.getPlayers().forEach(shower);
``` 
And it can turn better and short. 
```java
team.getPlayers().forEach(p -> p.printName());
```
Well, the lambda is not a monster. Until now. ;) 