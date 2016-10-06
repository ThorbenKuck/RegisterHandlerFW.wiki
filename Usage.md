# A basic Overview of how to use the RHFW

The RegisterHandlerFrameWork is split up into 4 steps. I am providing only one example right here, but sooner or later the Wiki will contain more detailed examples of the 4 steps.

### 1: Including the objects

Before you can use any object, you have to provide it to the DataOutputPipe, so that every Register can access it. There are other ways, which you can find [here](https://github.com/ThorbenKuck/RegisterHandlerFW/wiki/1:-Including-the-object). Let's assume, we have the class Foo, which we want to include. It looks like this:
``` Java
public class Foo implements RegisterModuleInterface {
    private int i;
    public Foo() {
        this.i = 0;
    }
    public int getI() {
        return this.i;
    }
    public int setI(int newI) {
        this.i = newI;
    }
}
```

The main class looks like this:
```Java
public class Main {
    public static void main(String[] args) {
        DataOutputPipe.loadAnnotatedModules();
    }
}
```

With the call of ``` DataOutputPipe.loadAnnotatedModules(); ``` we tell the DataOutputPipe to load all classes which we want to be included.

### 2: Getting a Register

Getting a register is easy as pi. We can make it more complex and more powerful, but we are going easy here.
Let's expand the main-class
```Java
public class Main {
    public static void main(String[] args) {
        DataOutputPipe.loadAnnotatedModules();
        Register ourRegister = RegisterHandler.pullAndGetNewRegister();
    }
}
```

### 3: Getting an object from the Register

### 4: Providing an object via a Register