[Link](https://github.com/Toubic/Workshop-2-Design/wiki/Workshop-2)

### Test of Application
I was easily able to follow the instructions to test the application. There was a link to an executable file which ran without any issues on my windows machine.

The program works as it should, however it does crash when you give it the wrong input. For example if you try to add a boat to a member id that is not registered. No error messages are shown, the program just exits. Which is fine since the reqs stated we do not need to show error messages. But the program should not crash.

The program could also do better with some input checking to make sure you input the right info in the first place. Other than that all functionality is there.

### Implementation and Diagram Conformity
The Class Diagram show the relationship between the classes correctly. However the classes themselves may be a bit too detailed. Though personally I agree that it seems more useful to have more details as that would facilitate programming.

The relation between classes does not need to be annotated in the same way as when making a Domain Model class diagram. Meaning you do not need to use multiplicity in the same way. For example multiplicity at the *source* end is not necessary. [1, Chapter 16.4 *Ways to Show UML Attributes: Attribute Text and*]

The sequence diagrams are a little confusing. Instead of drawing three arrows to create a member and show that we are passing information it can be put as one arrow with a call. [1, Chapter 15.1 *Sequence and Communication Diagrams*, Figure 15.3 showing the creation of a new entity in a sequence diagram]

### Architecture
The Program class seems to be implemented as the view and the very first thing that happens in the Program class is database operations which would do better in a dedicated Database model. [2, L04 Model View Controller]

The MemberDatabase performs View functionality when printing each member to the view. To maintain a Model/View separation the MemberDatabase class should return a list of members to display. The printing should be done in the view, not in the model.

The model is specialised for a console application which can be seen as it returns a formatted string to represent the member(s) and the boat(s). This job could be taken over by a controller that "translates" from the model to the view.

### Quality of Implementation and Source Code
The code quality is overall good. However there are a few cases of repeating code (Console.WriteLine("Enter member Id:")) which could be broken out into its own function and just be called repeatedly. That would also take care of typos that easily creep up on you when you retype the same stuff over and over.

Naming is mostly good, though there are a few cases when one gets lost. For example the jump from i to y as an index in the Streamreader operation in the Program class. Though that might be a naming convention I have missed. There are also a few cases of theMember for example which could just be named member for a cleaner code. [3, *Chapter 2: Meaningful Names*]

### Quality of Design
Objects are connected with association rather than ids which is good. The separation of classes are good, though there could have been a controller class to act as middleman between model and view. Also at times the model performs jobs the view should have, like render strings to output.

Encapsulation could have been used more generously. When I first looked at the class diagram I thought the visibility modifiers were wrong since most of them were set to public for things I felt should have been private to maintain good OOP practice. For example name and social security number on member. For example on the member class there are currently 4 public fields. They should all be made private with get and set properties (if needed). As they are set now they can easily be changed outside the class without any form of check that it is done correctly.

### Would the Diagrams help me as a developer?
The class diagram is helpful and shows how each class is meant to be implemented. The interaction diagrams are a little bit confusing at first making it seem like you need to make several seperate calls to create a member for instance. With the fixes suggested in this review it should be fine.

### Strong points
The application works and it is easy to follow the flow between classes.

### Weak points
The separation between model and view is not maintained completely throughout the code.

### Summary
The code is good and fairly easy to follow. None of the classes are too big and mostly stick to doing one thing though there are some crossovers.

After implementing the fixes suggested here the application should fulfill the requirements for a pass grade.

## References
1. Larman, Craig. 2005. *Applying UML and Patterns (Third Edition)*
2. Lectures, Object Oriented Analysis and Design at Linnaeus University 2016
3. Martin, Robert Cecil. 2008 *Clean Code*