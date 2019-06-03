# Social Cartography
[Here](https://social-cartography.github.io/social-cartography) is a link to the working demonstration. 

## Background
Social Cartography is a story telling tool. It lets you tell a story about a group of people, how they are related to each other, (current version), and how their relationships change over time. This is achieved in an abstract way, arising from prior difficulties in conveying the regraphed nature of our online existences. 

## Input Formats
### First Names@Last Name
This format acts as sort of a family tree maker. It is suitable for small groups of people, typical families should work, dynasties might require some tweaking. To begin, start with yourself. Enter YourFirstNames@YourLastNames and hit Enter. You should see three cubes appear: One for the group "YourLastNames" one for you, and one for your role in that group. I've decided to break up reality that way, because adding more elements serves to space out the graph, alleviating the 3D occlusion problem in large graphs. 

### Full Name@Group Name
You can make up anything here. For clarity, I recommend using full names instead of acronyms, and leaving parts of the identifier marking a superordinate to its own group. For example, Nevada, US should be entered as 

* Joshua Moore@North Las Vegas
* North Las Vegas@Nevada
* Nevada@United States
* United States@Earth

Unfortunately, there is a limitation on the amount of vertices and edges that can be simultaneously displayed, but I'm currently working on that.

As you enter current and former last names, assuming the tradition that someone accepts someone else's name, you get a sense of whose in your family. Don't go too far back, or things will get crowded, but I intend to add support for date ranges to overcome that. 

### Person@Sub@Organization
Not supported yet, possibly the next thing I'll work on. It would just assume anything following an at is a group. 

### Basically: Part@Composite
This goes both ways. in the micro and in the macro. Just be sure to give everything you need to unique names for now. 

## The File Menu
You might have noticed the words File and Info. Click on them, they behave like what is called an accordion. Under File, you can either save your work to a filename of your choosing (It's a text file containing json, so I go with the convention .sc.json, but you are free to go with whatever.), or import a file you have available on your hard drive. 

## Privacy
Nothing you do here is saved by me, once you access the page, which of course can and is logged somewhere, you can do as you please within the confines of this web page. Nothing you type in the search box is sent to a server by me. I don't know what everyone else is up to, but if in doubt, just download the source and install it on your favorite web server.
