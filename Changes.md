### Refactored Program.cs and RegistryView.cs
I agree with Axel that the class is way too long and mostly does what the View is supposed to do anyway.
I did however find it hard to see what I was supposed to hand over to the controller. I guess my RegistryView is a bit of a ViewController.

### Split the RegistryView class into 2. One to render and one to handle UI.
When I refactored Program.cs I realised that my RegistryView class would quickly become even larger than the Program class was. So I split all the simple output rendering to its own class.

### Renamed Database.cs to Registry.cs
I agree with Axel about the naming of the Database class. There is less confusion with this naming.

### Removed dead code
When I refactored the code I found an unused method in the View to output boat information that I removed. No reviewer noticed the unused method and I can't even remember when I added it. Must've been during early stages.

### Removed ToString methods on the models for Boat and Member
Axel was correct when he pointed out that rendering strings to represent the models belongs to the View. So I simply removed that and redesigned the output methods in the View.

### Redesigned Sequence diagrams to match the new flow
Since I renamed and refactored certain things changed in my design. Naming would be the obvious but there were also now methods that no longer needed arguments provided and since I broke out the rendering to it's own class I had to add that in the diagrams.

### Redesigned Class Diagram based on feedback and litterature
To be honest this one was just as much due to Axel's feedback as it was due to me catching up on the course. The first submission was in the middle of a move for me and setting up a new internet provider took a couple of weeks longer than expected. As a result I was bound by data restrictions on my cell phone's 4G network. Now with proper internet again I am doing my best to catch up. The associations between classes were all represented as dependencies and also lacking some real dependencies. The new diagram is a complete rework of the old one and should hold up to standards.

### Updated Install Description
Axel pointed out that he had some issues with running the program in Visual Studio for the first time. His problem was regarding getting the Newtonsoft JSON package. He recommended that the package should be included. The fault here did not lie in that the package was not included, which it already was, but in my description which poorly explained that if you had any issues to use NuGet to get that package. I updated the description to better reflect that the package is included but to update it in case of any issues. This is in case there are any issues with the external package to handle JSON.

### A note on public BoatsOwned
Axel pointed out the problem with having the list of BoatsOwned as public and recommended I return a read only list instead. I tried this implementation but no matter what I did I ran into issues with Newtonsoft JSON as the deserializer couldn't deserialize into a read only collection. Therefore I decided to keep the list as is. I did set access modifier of the set property to private but I know that is of little help as the content of the list can still be modified outside of the class. This is a problem that I was unable to solve due to Newtonsoft's issues with JSON deserialization.