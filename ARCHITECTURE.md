### Architecture

![Texto alternativo](https://scontent.flpb1-2.fna.fbcdn.net/v/t39.30808-6/438118244_1976606942742483_1761838737622224591_n.jpg?stp=dst-jpg_p180x540&_nc_cat=102&ccb=1-7&_nc_sid=5f2048&_nc_ohc=ghHAG9kNRn8Q7kNvgEUiZFk&_nc_ht=scontent.flpb1-2.fna&oh=00_AYAM4goUx8L4hqRwcYwM3_eVAW24KW4uYykW-Bv6NpvI5Q&oe=6653EA84)

### Link to Diagram
[Link](https://drive.google.com/file/d/1dQ-iQxa1u8PQ1M5YM4yyjGI1A4xD7HML/view)

### The Three Layers

When developing an application, I like the three-layer approach. Domain, Application and Infrastructure. It's the first thing I write when I start a project....

![](https://lh7-us.googleusercontent.com/In2ogiaYRPB16HM0wa6GR_2opRDu43nGKRV6pOCgDXX15CxhJlc70gv9oAQ8sikyjFDs1-tNx_ockC3MOgWSJ7FWLzpTORorPMWGWjPdiGBjwYY7XFE8qdQZ-kZgMr1JWCMTmz9RPBuvYSC52neJpGk)

### The Importance of Layers

When starting a project it is very important to be clear, coherent, understandable. In this case the separation by layers is a great tool that helps us in all of the above.

A great example of a good use of this can be when trying to abstract the video game Mario Bros where we can divide it into enemies, levels, music, etc.. Everything will be well separated in different sets, so to speak, but if we put it all together, that is to say at the same time that we organize the enemies, together with the score tasks, together with the login, everything is mixed and it will be very difficult to know where the error is or if one has dependence of another one.

### Technical Definition

#### What is Game Controller?

Basically it is in charge of the collisions of the game, besides handling the events that could happen in the game and we can control them, you upload this uses the Game Manager and the infrastructure that come to be the other functionalities of the game.

#### What is Game Manager?

This will be in charge of ways the different states and in which circumstances will apply each of these in the game, in here is the start of the game, since whenever the user starts the game, you can do it from the first level only, the update game, in this case will be used when the player moves the place on the map, also you can see this of the hidden worlds when Mario enters a pipe for example. And finally, at what point the game will end, it will be evaluated whether the character runs out of life, as if he reached the end of the level map.

#### Levels Management

In here you will manage the different levels that the game could have, that is to say you will see all the elements of the map, as being the obstacles, powers, enemies, etc.. That is to say all the elements that the level will have, so that if we want to change some element of the level or to create more levels we will already have a specific section for the change.

#### What is the Chance Of Responsibility?

As we well know this strategy allows us to delegate responsibilities, an example where we apply this would be in the music because although throughout the game there is music and sound effects these can be changing or be applied at some specific time, then we can specify that it will be a music, which will be applied when Mario door or when you win a power for example.

#### What is the Compose Patterson?

It is a technique that allows to combine functions so that the result of a function is passed as input to another function. This could be used at the moment of creating the characters since they can be enemies as well as characters or the protagonist himself.

#### What is singleton and positive features?

Basically with the architecture is that a single instance is handled when trying to create an enemy, place a music for example. Another great advantage is that the access is global, i.e. it provides a global point of access to the single instance, allowing clients to obtain the instance in a simple and consistent way.

### Bibliography

Carter, M. N. (2018, September 22). Dividiendo tu código en capas - Matías Navarro Carter - Medium. _Medium_. [https://medium.com/@mnavarrocarter/dividiendo-tu-c%C3%B3digo-en-capas-2d6e50ad4569](https://medium.com/@mnavarrocarter/dividiendo-tu-c%C3%B3digo-en-capas-2d6e50ad4569)

Wiki, C. T. N. (n.d.). _Super Mario Bros._ Nintendo Wiki. [https://nintendo.fandom.com/es/wiki/Super\_Mario\_Bros.#:~:text=perder%C3%ADa%20una%20vida.-,Niveles,igual%20que%20su%20banda%20sonora](https://nintendo.fandom.com/es/wiki/Super_Mario_Bros.#:~:text=perder%C3%ADa%20una%20vida.-,Niveles,igual%20que%20su%20banda%20sonora)

_Chain of responsibility_. (n.d.). [https://refactoring.guru/es/design-patterns/chain-of-responsibility#:~:text=Chain%20of%20Responsibility%20es%20un,siguiente%20manejador%20de%20la%20cadena](https://refactoring.guru/es/design-patterns/chain-of-responsibility#:~:text=Chain%20of%20Responsibility%20es%20un,siguiente%20manejador%20de%20la%20cadena)

Toledo, Y. L. (2021, September 24). ¿Qué es composer? ¿Por qué utilizar composer? _Mox Networks_. [https://mox.cl/blog/107/que-es-composer-por-que-utilizar-composer#:~:text=Composer%20es%20un%20sistema%20para,a%C3%BAn%20contin%C3%BAan%20dirigiendo%20el%20proyecto](https://mox.cl/blog/107/que-es-composer-por-que-utilizar-composer#:~:text=Composer%20es%20un%20sistema%20para,a%C3%BAn%20contin%C3%BAan%20dirigiendo%20el%20proyecto)

Бранниган, З. (2024, March 29). _Patrones de diseño: Singleton_. JavaRush. [https://javarush.com/es/groups/posts/es.2365.patrones-de-diseo-singleton](https://javarush.com/es/groups/posts/es.2365.patrones-de-diseo-singleton)