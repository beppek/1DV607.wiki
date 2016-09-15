![domain model](https://github.com/beppek/1dv607/wiki/img/tomasgrupp.png)

### As a developer would the model help you and why/why not?
In short: yes. The long version goes something like this:

The Model does in fact describe the domain. From a developer's point of view there are some good points and some things that could be done better.
First of all it is clear that there will be different users with different priviliges since there is an *Authentication* class that assigns roles. The Person class is then split into different roles which are able to do different things. Possibly the roles should have been defined as their own conceptual classes following the guidelines set up by Larman[1, Chapter 9.12 Guideline: A Common Mistake with Attributes vs. classes].

The descriptions of the relations are good, however the relations themselves are noted with arrows which denotes

### Do you think a domain expert (for example the Secretary) would understand the model why/why not?


### What are the strong points of the model, what do you think is really good and why?


### What are the weaknesses of the model, what do you think should be changed and why?


### Do you think the model has passed the grade 2 (passing grade) criteria?
Yes

1. Larman, Craig. 2005. *Applying UML and Patterns (Third Edition)*