The beginner tutorials demonstrate the most common use cases and explain basic concepts. We encourage you to do all the tutorials. If you work through all tutorials you will have simple invader like game. At the end of those tutorials you should be able to think in entity system like schema, entity system needs a different kind of approach to get the job done.

# Preparation
First you have to download [JME 3.1](https://github.com/jMonkeyEngine/jmonkeyengine/releases/tag/v3.1-alpha1) and make it work, it is pretty straight forward. Further more download as well [Zay ES](https://github.com/jMonkeyEngine-Contributions/zay-es/releases) and its dependencies [guava](https://code.google.com/p/guava-libraries/wiki) and [slf4j-api](http://mvnrepository.com/artifact/org.slf4j/slf4j-api). After that start a new game project in JME with the following steps: "New Project -> JME3 -> BasicGame"

The jars can be simply added with: Right click your project "Properties -> Libraries -> Add JAR/Folder". You can have them where every you want, I personally have them in a lib folder in my JME3 project.

# Invaders
## About the Author
My Name is Christian Liesch and got into game programming out of curiosity. In real life I make a living programming reverse proxyies based on apache in C/C++. I'm fare away from a typical gamer and like programming much more.
The way to program a game was a difficult path for me as I often ended up somewhere in a corner. I stumbled over entity component systems reading the advanced wiki chapters of jME3. But the samples I found and also the description I found leaved me completely helpless until I found asteroid panic which I could study. A new world opened to me and I saw a way out of my difficulties I had. The entity system brought me back the old day of hacking a ZX81 as a 13 year old child over 30 years ago. I found a way to cleanly separate logic, data and representation. With entity system I was able to write down a simple game in less than 24 hours, which tooks me weeks and months in the classical way.

My case study is my first entity system based game I wrote polished for you. I learned a lot and want to share my findings and learned lessons with you. It's an invader like game.
* [About](About Christian Liesch)
* [Intial Setup](Initial Setup)
* [Visualization](Visualization)
* [Move it Around](Move it Around)
* [Shooter](Shooter)