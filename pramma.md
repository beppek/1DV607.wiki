# Peer Review of Anton Månsson and Mikael Andersson

Before I get started with the review I just have to point out that my experience with Java is extremely limited.

### Compile
I have not compiled the code as I don't have a Java IDE. My bandwidth is limited so I will not get one for the sole purpose of compiling code for a peer review. However Java code is in many ways similar to C#, so I will stick to the code.

### Execute Runable
There are no instructions that I could see so the repo doesn't contain any information about where to find a runable. My limited experience with Java means I don't know where to look for one, or even what it's supposed to look like.

### Diagram - Implementation Conformity
Unfortunately the Diagram does not conform to the implementation and changes that have been made to the code base during this workshop. Some things are missing, like Observer pattern. More details on that can be found below.

A minor mistake can also be found just inside the model where a class box named Object can be found. This is obviously not meant to be there and can easily be forgiven. However simply removing it will declutter the view. Or better yet, renaming it *Observer* and using it in the implementation.

### Hidden Dependency Between Controller and View
I can see that an attempt at handling the dependency between the controller and the view has been made, however all it has done is abstract away the dependency which is still there. It can be a little bit tricky to figure out what is meant by this "hidden dependency" as indeed we should still look to the view to handle the input. However, that means any code that points to one view in particular should not be used. In this case we are checking for a certain character. This is a console oriented solution. If we wanted to change the view to a GUI based solution we would need to rewrite the controller as the return from the getExpectedInput method will return something other than a character.

A better solution would be to use an enum to represent the input choices, cast to that in the view and return it. That way the controller doesn't need to worry about exact user input from the view and would be able to couple with any view.

### Use of Strategy Pattern
Looking at the Class Diagram the Strategy pattern seems to be implemented the correct way. Once you start to look at the code however you start to see some minor things that need to be fixed. For every new rule that is added to the implementation a new method is created in the RulesFactory class. I would suggest looking at the implementation of the GetNewGameRule method. The use of specific methods for each rule places the decision of which rule to use outside of the factory and thus creates a hidden dependency to the strategy itself. The classes and methods outside this class should not need to know which rule to call.

The implementation of soft 17 itself is also not correct. The rules state that the dealer should take a new card if the score is 17 and one of the cards is an Ace. First of all this implementation checks if the score is less than 21 which is irrelevant in this case. The dealer should not take a new card if the point is over 17. Secondly this method is also making the assumption that the Ace hasn't already had it's value lowered.

A better solution would be to check the total max score before any lowering of an Ace's score and use that to determine the soft 17.

You can read more about using Strategy with Factory in the book Applying UML and Patterns [1, Chapter 26.7 *Strategy GoF*]

### Duplication of Code
An attempt has been made at removing the duplicated code and it is indeed removed from the Dealer class which is the information expert in this case, but the same duplication still exists in the interface class INewGameStrategy (param deck should no longer be needed) and in the implementations of this interface (AmericanNewGameStrategy and InternationalNewGameStrategy). I would suggest rewriting the code in Dealer class to handle whether a card should be shown or not and use that method from the implementations of INewGameStrategy.

### Observer Pattern
Immediately while looking at the Class Diagram I see that the Observer pattern is missing. Either this is an oversight in the redrawing of the diagram or the implementation is incorrect. However, after studying the implementation of the Observer Pattern I see nothing wrong so I just assume it has been overlooked in drawing the diagram.

Though to make the observer subscription simpler I would argue that the dealer is the subject that needs to be observed as the dealer hands cards to all players including himself (ie Information Expert) [1, Chapter 17.11 *Information Expert (or Expert)*]. A refactoring of the observer code would limit the need to add a subscriber to each new participant in the game.

### Class Diagram Update to Reflect Changes
As previously stated the Class Diagram is not up to date with the code and does not reflect all the changes.

### Would the Design/Implementation Pass Grade 2 Criteria?
Currently I would say no as there are too many missed requirements and inconsistencies between implementation and diagram. With fixes as suggested the assignment should however pass grade 2 criteria.

## References
1. Larman, Craig. 2005. *Applying UML and Patterns (Third Edition)*