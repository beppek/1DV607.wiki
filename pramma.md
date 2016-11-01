# Peer Review of Anton Månsson and Mikael Andersson

Before I get started with the review I just have to point out that my experience with Java is extremely limited.

### Compile
I have not compiled the code as I don't have a Java IDE. My bandwidth is limited so I will not get one for the sole purpose of compiling code for a peer review. However Java code is in many ways similar to C#, so I will stick to the code.

### Execute Runable
There are no instructions that I could see so the repo doesn't contain any information about where to find a runable. My limited experience with Java means I don't know where to look for one, or even what it's supposed to look like.

### Diagram - Implementation Conformity
At first glance I notice that Soft 17 Implementation is missing from the class diagram. I also can't see any Observer pattern. These are two patterns I expected to find in the diagram. However after studying the code I see that this diagram reflects the implementation. Therefore the conformity is there, the problem lies in the implementation which I will go through below.

### Hidden Dependency Between Controller and View
The hidden dependency between controller and view is still there. In this case the hidden dependency is relating to the type of view we are working with. The GetInput method returns a character, which is clearly a console based solution. This means that the controller would need to be rewritten if the view changed to a GUI. A solution to this would be to create an enum with all the input selections, cast to that in the view and return it.

### Use of Strategy Pattern
When I look at the Class Diagram it seems like soft 17 has not been implemented at all. When I dive into the code I see that soft 17 has been implemented inside the BasicHitStrategy class. This defeats the purpose of having different rule strategies and a factory to create them. In this case it also overwrites the BasicHitStrategy that was originally there. Soft 17 should have its own class and implementation of IHitStrategy. I would suggest reading more about Strategy using Factory pattern in the course literature [1, Chapter 26.7 *Strategy GoF*].

Another thing to consider is that the current implementation of soft 17 duplicates code (code to find an ace can now be found in several places in the code as well as counting score). My suggestion would be to break out this code and implement it in the Information Expert [1, Chapter 17.11 *Information Expert (or Expert)*].

The implementation of the different win conditions is correct and follows the Strategy pattern well.

### Duplication of Code
The duplication of code has been handled in all instances that I can think of. However, a minor artefact of that duplication remains in the parameter *a_deck* in INewGameStrategy and its implementations. This parameter is no longer needed and can be removed.

### Observer Pattern
The Observer pattern is missing from the Class Diagram and when I dive into the code looking for it I return empty handed. Judging by the commit *rip observer* there was once an attempt at implementing the observer pattern which was later removed. I personally didn't find the Wikipedia link provided on the assignment home page to be of much use, a better description for me was dofactory.com [2, http://www.dofactory.com/net/observer-design-pattern], even though this site is for C# the similarity between the two languages might be enough to provide some help. I looked at the abstract example to see the thought behind the pattern and make it easier for me to translate over to my own implementation. I also found the chapter on Observer pattern in the course literature to be of help [1, Chapter 26.10 *Observer/Publish-Subscribe/Delegation Event Model (GoF)*]. Looking at the diagram that explains the pattern can provide some tips too [1, Figure 26.22 *The Observer pattern*].

### Class Diagram Update to Reflect Changes
As far as I can tell this class diagram is updated to reflect the changes that has been made.

### Would the Design/Implementation Pass Grade 2 Criteria?
Currently I would have to say no. There are a few missed requirements that need to be fixed first. First of all the hidden dependency needs to be removed. Then we have the problem with Soft 17 simply overwriting the BasicHitStrategy which should not be the case and that the Observer pattern is missing altogether.

With these fixes and an update to the diagram the solution has the potential to be passed.

## References
1. Larman, Craig. 2005. *Applying UML and Patterns (Third Edition)*
2. Dofactory, accessed 1 November 2016 www.dofactory.com