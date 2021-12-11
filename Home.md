Welcome to Worldscapes Engine wiki!

If you want to know more about Engine - take a look at [About](./About-Engine) page.

Before we start, it's improtant to describe documentation structure.

Each article describes one of the aspects of engine. It can give just brief intoduction in what will be detailed in more specific articles.

When describing parts of Engine, article should cover those points:
1. What the subject is?
2. What problems does it solve? (Why is it needed in Engine?)
3. What does it do to achieve this goal?

After covering those questions there might be more deep description of how it works.

# Why to create custom engine instead of using existing ones?

The main point of creating custom engine is to provide solution for architecture. Other engines give toolset for basic game features, scene representation as game objects. But many important questions are not solved. How to serialize game state? How to organize network communication? How to organize game objects that interact with each other? Of course, those questions can be solved in those engines, but it requeres additional awareness from developer and increases developement complexity.

But what's important, some general architectural problems are almost unsolvable with exisiting engines: 
1. **They mix data with game world logic and presentation logic altogether**. Without clear separation it complicates project and leads to mess and more bugs. When those concepts are clearly separated we can benefit from extra optimization, create space for additional features and customization of different parts of engine.
2. **They do not organize data flow inside of game**. It leads to exponential complexity grows, excess bugs and even performance degradation that is hard to fix.

Those problems should be addressed by engine architecture and not by users who create their own products.

Also, **engine is needed for specific project**. Because of that, it would be easier to develop project in engine with strictly aligned features _**if designed carefully**_.

# Why to use Javascript instead of other languages?

While Javascript lacks some important features like multithreading, linear arrays (as we know them from other languages), direct memory optimization, it still provides high performance because of real-time optimizations and performance overhead is reduced with time.

Because of that, when using Javascript we sacrifice a bit of performance for sake of other advantages:
1. Easy crossplatform and browser integration
2. Users can concentrate on high-level game development without low-level details, so development goes faster
3. Javascript has good support for functional features which allow user to think in more data-driven manner
4. HTML, CSS and tons of UI libraries to be used which allow much cleaner and fast UI developement
5. It makes easier to create additional tools for engine