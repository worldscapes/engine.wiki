Welcome to Worldscapes Engine wiki!

Before we start, it's improtant to describe documentation structure.

Each article describes one of the aspects of engine. It can give just brief intoduction in what will be detailed in more specific articles.

When describing parts of Engine, article should cover those points:
1. What the subject is?
2. What problems does it solve? (Why is it needed in Engine?)
3. What does it do to achieve this goal?

After covering those questions there might be more deep description of how it works.

# Why to create custom engine instead of using existing ones?

The main point of creating custom engine is to provide solution fo architecture. Other engines give toolset for main game mechanics, game scene organization as game objects. But many important questions are not solved (How to serialize game? How to organize network? How to organize game objects to interact with each other?). Of course, those questions can be solved inside of them, though, it requeres additional awareness from developer and increases developement process complexity.

But what's important, some problems are almost unsolvable with exisiting engines: 
1. **They mix data with game logic and it's presentation**. Without clear segregation it complicates project and leads to mess and explicit bugs. If those concept are clearly segregated we can benefit from extra optimization, create space for additional feature integration or easy customization of different parts of engine
2. **They do not organize data flow inside of game**. It leads to exponential complexity grows, excess bugs and even performance degradation. With organized data flow it's possible to improve

Those problems should be considered and solved by engine architecture and not by users who create their products.

# Why to use Javascript instead of other languages?

While Javascript lacks some important features like multithreading, linear arrays (as we know them from other languages), direct memory optimization, it still provides high performance because of real-time optimizations and performance overhead is reduced with time.

Because of that, when using Javascript we sacrifice a bit of performance for sake of other advantages:
1. Easy crossplatform and browser integration
2. Users can concentrate on high-level game development without low-level details, so development goes faster
3. Javascript has good support for functional features which allow user to think in more data-driven manner
4. HTML, CSS and tons of UI libraries that can be used for presentation allow much cleaner and fast UI developement