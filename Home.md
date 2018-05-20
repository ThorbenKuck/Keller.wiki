The Keller-Framework is a basic foundation for any Application/Framework/... which provides ground-work for some of the most common (and even some extravagant) patterns and design principles.

Keller is designed modular, so you don't need to bloat your application.

Keller currently consists of the following modules:

1. [keller-core](https://github.com/ThorbenKuck/Keller/wiki/keller-core)    
   This module holds multiple bases for working on and with Keller. It expands on the Collections provided by Java, provides annotations, Pipelines, ..
2. [keller-cache](https://github.com/ThorbenKuck/Keller/wiki/keller-cache)     
   This module provides a simple, observable, low-level cache.
3. [keller-comm](https://github.com/ThorbenKuck/Keller/wiki/keller-comm)     
   A simple implementation of the Command-Pattern. Commands are queued within an Enforcer for execution.
4. [keller-di](https://github.com/ThorbenKuck/Keller/wiki/keller-di)     
   Not a DI module! keller-di provides an annotation-driven (which are querried at runtime, so no code-generation) di-management
5. [keller-event](https://github.com/ThorbenKuck/Keller/wiki/keller-event)     
   google.guava.EventBus 2.0. This EventBus is abstracted through the strategy pattern, which means the dispatching process can be done however you like
6. [keller-mvp](https://github.com/ThorbenKuck/Keller/wiki/keller-mvp)     
   Harder to understand, keller-mvp provides a base for using the Model-View-Presenter Pattern with whatever UI-API.
7. [keller-nio](https://github.com/ThorbenKuck/Keller/wiki/keller-nio)     
   NIO in itself is not the best designed part of the JDK. NIO provides a simple reactive wrapper for NIO.
8. [keller-repo](https://github.com/ThorbenKuck/Keller/wiki/keller-repo)     
   Sometimes you need a repository that is connected to whatever. This will be the foundation you are looking for.
9. [keller-state](https://github.com/ThorbenKuck/Keller/wiki/keller-state)     
   Ever wanted to turn your existing business-logic into a state-pattern without the need of implementing another interface? keller-state provides an annotation-driven way for this, on the foundation of keller-di.