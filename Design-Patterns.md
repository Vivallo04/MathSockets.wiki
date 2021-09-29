

Design patterns are typical solutions to commonly occurring problems in software design. They are like pre-made blueprints that you can customize to solve a recurring design problem in your code. Here are the design patterns we used in the creation of the game.

Singleton: Singleton is a creational design pattern that lets you ensure that a class has only one instance, while providing a global access point to this instance. We use singleton for the Server and Board instances so that we make sure there’s only one instance of each object at runtime. For instance:
private GServer() throws IOException { init(); }

`public static GServer getGServerInstance(){`

`if (gameSever == null) {`

`gameSever = new GServer();`

`}`

`return gameSever;`

`}`

`dvh dkvh

as cka vd

dk dsk`

Observer: Observer is a behavioral design pattern that lets you define a subscription mechanism to notify multiple objects about any events that happen to the object they’re observing. The Observer pattern handles the server requests and sends a JSON file to the clients stored in an array.

Abstract Factory: Abstract Factory is a creational design pattern that lets you produce families of related objects without specifying their concrete classes. We use the Abstract Factory method for randomly populating the tiles on the game Board.

State: State is a behavioral design pattern that lets an object alter its behavior when its internal state changes. It appears as if the object changed its class. It lets the game behave differently, depending on the State. The MathSockets class contains a reference to a StateMachine object which performs most of the work of the game.