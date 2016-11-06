There were some changes that I made before getting the only review of my implementation that I receieved. Those changes were made while I was reviewing other people's code: an excellent chance to see what you may have done poorly yourself.

### Add missing association between Dealer and IAdvantageStrategy
Not much to say about this, I forgot to add the association in my first submission. I discovered this while doing my own reviews. This was also pointed out by Janty Azmat in the review of my diagram.

### Changed dependency to association
Janty pointed out that my dependency relations from CardObserver to Game and View should be association. I agree and changed it. The same was true for Dealer to IObserver.

### Added missing dependency from PlayGame to MenuSelection
Janty also pointed out a missing dependency between PlayGame and enum MenuSelection. I agree and added the dependency in the class diagram.

### Removed unused params in INewGameStrategy and its implementations
While doing my own reviews I discovered that these params were unused and could safely be removed from all implementations of INewGameStrategy. This was also suggested by Janty Azmat.

### A note on Soft 17 rule variant
Janty pointed to a bug in the code for Soft 17, however that code does not exist. The method first checks for total score of cards before any Ace has had its value lowered, meaning only one Ace can have its value lowered for the soft 17, making it a correct implementation of the Soft 17 rule. Janty agreed after having studied to code once more.

### A note on player advantage strategy
Janty suggested that I change the order of checking for who has a score greater than max score to give the player the advantage. However, since my interpretation of the rule for player advantage is that the player only gets an advantage if the dealer and player have the same score, I will keep it like it is.