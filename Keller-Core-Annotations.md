## Introduction

Currently, keller-core provides some annotations. Those annotations are not meant for the runtime. There Retention is the Source. Those annotations are used to provide a better readbility for the developers. It is planned to introduce annotation-processors along the way, but currently, that is still just a dream.

## Annotations provided by Keller

keller-core provides 7 annotations, which are used for readbility. Those are:

* @ApiLevel    
  This annotation is used, to signal any developer, that is using you application, that the annotated Method, Class, Interface, Parameter, Constructor, ... is not designed to be exposed.    
  So, most of the time, this Annotation is used on package-private classes, which should not be public. But it is also used on Utility-Classes, which have one/two/... Method(s) which are meant for the internal classes, that may be used, but will not be specificall annotated with @Deprecated before they are changed or removed.

* @Asynchronous    
  This annotation is to used to signal, that a method-call is executing whatever it wants to do, within another Thread. Put simply, this annotation will signal, that when using the annotated method you will have to expect results that may verry based on the mood of you cpu.

* @Experimental    
  Experimental might be the simplest one. Any Method annotated with this annotation is not 100% safe to use at the current point in time. The specific meaning might varry from developer to developer. Maybe no test exists yet, or maybe the function was just introduced and is not testable throughly. In Any case, this annotation means the following (from the javadoc):
> [The annotated method] might still function as proposed, but it is not recommended to rely on its behaviour since it might be subject to change.

* @Synchronized    
  Synchronized signals, that the annotated class does **under no circumstance** extract work into different Threads. Thats it.

* @Tested    
  An annotation used for classes, to show what test is testing the provided class. Because of the @Tests annotation, this this annotation might be added multiple times. So, for example, if you have a database-framework, you might want to test the internal classes as a unit test (which is good), but a unit tests cannot connect to the Database itself (since this would break the unit). So you have 2 Tests, a unit and an integration test. You might annotated the Database class the following, so that whenever another developer is wondering why something is not as he expected it to be, he can simply check out the 2 provided annotations:

```java
@Tested(responsibleTest = "x.y.z.database.DatabaseTest")
@Tested(responsibleTest = "x.y.z.integration.database.DatabaseIntegrationTest", unitTest = false)
class Database {
  //...
}
```

* @Testing    
  This is the counterpart to @Tested. It is used on integration or unit-tests and expects the classes, that are tested with this test. So, if we stick to our database example, we would have 2 tests, a unit and an integration-test, which are annotated the following way.

```java
@Testing(Database.class)
class DatabaseTest {
    // ...
}
```

```java
@Testing({Database.class, DatabaseConnector.class, ...})
class DatabaseIntegrationTest {
    // ...
}
```


## Future sight

As you might have noticed, some of those annotations are perfect for an annotation processors. This is the goal in the near futur. To provide processors, that (for example) produce a warning when using any method annotated with @Experimental or that verrify that any class annotated with @Synchronized does not use seperate Threads at all.