![domain model](https://github.com/beppek/1dv607/wiki/img/tomasgrupp.png)

### As a developer would the model help you and why/why not?
In short: yes. The long version goes something like this:

The Model does in fact describe the domain. From a developer's point of view there are some good points and some things that could be done better.
First of all it is clear that there will be different users with different privileges since there is an *Authentication* class that assigns roles. The *Person* class is then split into different roles which are able to do different things. Possibly the roles should have been defined as their own conceptual classes following the guidelines set up by Larman[1, Chapter 9.12 *Guideline: A Common Mistake with Attributes vs. classes*].

The descriptions of the associations are good, the arrows make the direction of the flow easy to follow. Though the association between *Boat*, *Booking* and *Calendar* are a little bit unclear. Does the boat need a calendar booking? With two seperate paths from the *Secretary* to the *Calendar* - one going over *Booking* - it is a bit unclear if *Booking* is meant to be used to book calendar events as well and if so, is the direct association between *Secretary* and *Calendar* necessary? If the association between *Booking* and *Calendar* is strictly to book a time to add the *Boat* to the *Berth* it might not be necessary since it is not "need-to-remember" [1, Chapter 9.14 *Associations, Guideline: When to Show an Association?*]. Whichever the reason the association would benefit from a description.

From a developer's point of view it would also be useful to know multiplicity beforehand. It might not be clear that a *Member* can have several boats for instance. Follow the guidelines set up by Larman [1, Chapter 9.14 *Applying UML: Multiplicity*].

### Do you think a domain expert (for example the Secretary) would understand the model why/why not?
We think a seperation of the *Person* class into *Member*, *Treasurer* and *Secretary* classes would increase the understanding of the domain expert as it would be clearer that it is indeed different kinds of users. In seperating the *Person* class you can also remove the *Authentication* class as it will already be clear that only users with the right kind of privileges can do a certain task and therefore take another step away from software and into the "real world" as described by Larman[1, Chapter 9.10 *Guideline: Think Like a Mapmaker; Use Domain Terms*].

Otherwise the descriptions are good and the associations are clear. The classes model the real world concepts needed.

### What are the strong points of the model, what do you think is really good and why?
The strong points of the model are among other things the arrows pointing out the flow of the associations between classes. The descriptions are good and the classes model the concepts from the real world without using too many associations and classes to do so.

Seperating the *Membership* into its own class follows the guidelines set out by Larman[1, Chapter 9.13 *Guideline: When to Model with 'Description' Classes?*].

### What are the weaknesses of the model, what do you think should be changed and why?
The associations between *Boat*, *Booking* and *Calendar* are a little bit unclear if they are necessary. The model could benefit from multiplicity notations.

As suggested above we would break the *Person* class into seperate classes. The enums for *Role* and *Type* feel a lot more like they belong in the design stage as they are purely software classes, not needed for the understanding of the domain.

Following Larman's suggestions to model with description classes maybe the events should get a class of their own, seperate from *Calendar* as it is the events themselves that are of note to users and they are merely stored in the calendar.

### Do you think the model has passed the grade 2 (passing grade) criteria?
Yes. With some changes as suggested the model has definitely passed the criteria for passing grade. However the model already describes the domain well enough in our opinion. The changes are only suggested to make it stronger.

#### *References*

1. Larman, Craig. 2005. *Applying UML and Patterns (Third Edition)*