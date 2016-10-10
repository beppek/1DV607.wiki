### Peer Review 1 By - Athanasios Bozios, Christina Koukou, Ningrui Chen

In short their peer review of our WS1 Model said:

* Add Treasurer as conceptual class
* Add password/username attribute to the Secretary/Member Classes
* Add a fee attribute to boat and also date to indicate on/off-season
* Add multiple association lines between boat/member, member/CalendarEvent and Secretary/CalendarEvent.
* Boat missing attributes described in requirements such as image, boat type and size.
* CalendarEvent is missing Date attribute
* "Contains" and "Needs" are too general and not good names for associations
* Secretary seems to have a "lists" association to CalendarEvents which were not listed in the requirements.

**What we did not add and why:**
We did not add Treasurer as a conceptual class either did we add fee attributes to boat and date to indicate on/off-season. The reason for this was because we are aiming at "passing grade" and as we had understood these were not a part of does requirements.

We did not remove the lists association between Secretary and CalendarEvent. The reason for this is because the requirements say that a person should be able to view a list of events. We interpreted this that every userRole should be able to view a list of events, not only a specific one.

**What we did add and why:**
We did add multiple lines between boat/member, member/CalendarEvent and Secretary/CalendarEvent. But this was something we added after we made the first version of the model but before we got the peer review answer so this change was already in place by then. We added this because we thought it would make the associations between classes a bit clearer. 

We added password/username as attributes to the Secretary and Member classes. We added this because we think that it was a very obvious way to make the model a lot clearer, something we had not thought of when we first created the model.

We added "date" as an attribute to ClaendarEvent and also size, image and type to Boat. The reason for why we added these was simply because somewhere along the way we had missed that these were a part of the requirements, and we realize our mistake when we read the Peer Review and took a second look at the requirements.

We did agree to that "Contains" and "Needs" probably aren't the best association names, but we could not think of any better names for those associations. At the end, we decided to change them to "Contain" and "Moors at".


### Peer Review 2 By - Isak Lundin

In short, his peer review of our WS1 Model said:

* Add multiple association lines to some classes
* Consider a better way on how to treat the Size attribute on the Boat Class (can it be small? medium? feet? meters? etc)

**What we did not add and why:**

We think his feedback was great and we do agree with all of it. However as of adding multiple associations this had already been changed when we got the review since we already have read the other review and made our updates by then. We did also think that his feedback on how the size should be treated was very good and this would have made the model better to some degree. We did however not find a simple way to add this to our model without having the redo a bigger part of the model. So we decided to not add this because the clarity that this change would bring to the model did not weight up for the work to implement it and we do already think that our model is good enough to show the basics about the domain and the problem description.