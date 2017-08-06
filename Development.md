Development Wiki, discussion and planning of new features for Chrome Smart Search.

> Until a working version of the tool is produced, I (Metroidaron) plan on working directly on the Master Branch for the majority of this period.

***

# Home Page/Base Page

### Page Layers Design
1. Layer 1 is the furthest away from the user and meant to house the background and anything else that should reside behind the text and not in the users way. 

2. Layer 2 is the HUD layer, this layer houses all of the Navigation and dashboard information that the user has selected.  This information could be a notepad of commonly referenced information,  a ToDo list, RSS stream, Email Stream, Weather, etc. 

3. Layer 3 is the Focus layer, this layer houses what the user should be focusing on, such as a search input, the time, a ToDo list, etc. 

4. Layer 4 is a "flashy" layer.  This layer is meant to display pop-ups that will time out, or animations that the user may have opted into using.  One example could be, the weather tool can use this layer to flash the current weather, having clouds roll in on a cloudy day, and lightning strikes during a thunder storm, these animations are expected to time out and disappear quickly though.