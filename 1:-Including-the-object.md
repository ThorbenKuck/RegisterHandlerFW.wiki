# The first step: "including the object"

Before you can use any object from any Register, you have to include them into the DataOutputPipe.
The basic idea is, that you include classes according to 1 of the 4 following pattern's. Everyone one of these has it's advantage and disadvantage.

### 1: Mark a package to be auto-implemented by the DataOutputPipe by implementing the RegisterModuleInterface-interface.
```Java
public class Foo implements RegisterModuleInterface {
    ...
}
```

This is one of the uglier ways, however this is also the most safe way of auto-including classes. Since the RegisterModuleInterface implements Serializable, the Register can "deep-clone" objects, it makes asynchronous tasks, which rely on the push-aspect safer.

### 2: Mark a package to be auto-implemented by the DataOutputPipe by annotating it with the @RegisterModule annotation
```Java
@RegisterModule
public class Foo {
    ...
}
```

This approach is the most pretty and slim looking. However, you should make sure, that only POJO'S (playn old java objects) are using this approach. Deep-clone is not supported with this annotation!

> [**NOTE**]: If you are using approach 1 or 2, please make sure to call 
``` DataOutputPipe.loadAnnotatedModules(); ``` 
at the start of the program. 

### 3: Include it manually to the DataOutputPipe
```Java
DataOutputPipe.add(Foo.class.getName(), new Foo());
```

For this approach, it is not needed, to mark the required class to be auto-included. If you were to call ``` DataOutputPipe.loadAnnotatedModules(); ``` it would not be overridden. But with this approach you make it harder for other developers to comprehend what is going on.

### 4: Include it manually to a Register
```Java
Register register = RegisterHandler.pullAndGetNewRegister();
register.pushModuleToRegister(new Foo());
```
This approach is only a short-term solution! If you use this approach, you would end up with only on Register containing the required Object. This comes in handy, if you need to share a certain object over the cause of some instances. But, you should note, that this object is not contained within the DataOutputPipe.

> The approaches 3 and 4 are like the approach 2 also just recommended for POJO's. The reason that you can use the classes independently from procedure to procedure, is because the object is cloned if you fetch it from the Register, so that you do not work with the same reference. If your object implements Serializable (one way or another), it supports deep-clone. If it does not implement Serializable, there is a fallback method for this, which may cause problems.