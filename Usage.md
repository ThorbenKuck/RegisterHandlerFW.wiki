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

The Register is now ready to use. Because we first said the DataOutputPipe to load all annotated modules, the register has now access to all Classes, which are inside the DataOutputPipe.

### 2.1 Sharing the Register to other procedures.

To make more than one procedure access the same Register, we have basically 2 options, but we will now use the "legere"-ID.  
To make a register accessible through a legereID, we have to Tell the RegisterHandler to "bind" a register to a certain legereID. Let's expand the main-class a bit further:

```Java
public class Main {
    public static void main(String[] args) {
        DataOutputPipe.loadAnnotatedModules();
        Register ourRegister = RegisterHandler.pullAndGetNewRegister();
        RegisterHandler.bindRegister("ourID", ourRegister.getRegisterId());
    }
}
```

Done. Our Register can now be accessed via
``` RegisterHandler.getRegisterForId("ourID"); ```

### 3: Getting an object from the Register

After we pulled a Register, we now can pull or fetch all classes accessible from the DataOutputPipe and globally "cache" them inside this Register. For that purpose, let's assume we have the class Foo, looking like this:

```Java
public class Foo implements RegisterModuleInterface {
    private int i;

    public Foo() {
        this.i = 0;
    }

    public int getI() {
        return this.i;
    }

    public void setI(int newI) {
         this.i = newI;
    }
}
```

Let's expand the main-class, so that we get the Foo-class from our Register.

```Java
public class Main {
    public static void main(String[] args) {
        DataOutputPipe.loadAnnotatedModules();
        Register ourRegister = RegisterHandler.pullAndGetNewRegister();
        RegisterHandler.bindRegister("ourID", ourRegister.getRegisterId());
        Foo foo = ourRegister.fetchAndGetModuleFromPipe(Foo.class.getName());
    }
}
```

Now we have access to the class foo from the Register "ourRegister". So the call of ``` foo.getI(); ``` would return 0;

### 4: Providing an object via a Register

You can provide a class in fundamental different ways. We are focusing at the safest and more reliable way right now. But before our provided new class has a notable different functionality, we have to do something with this. In this case, we will change i to 3.

```Java
public class Main {
    public static void main(String[] args) {
        DataOutputPipe.loadAnnotatedModules();
        Register ourRegister = RegisterHandler.pullAndGetNewRegister();
        RegisterHandler.bindRegister("ourID", ourRegister.getRegisterId());
        Foo foo = ourRegister.fetchAndGetModuleFromPipe(Foo.class.getName());
        foo.setI(3);
    }
}
```

After that is done, we now will set ourRegister to use the updated foo-object:

```Java
public class Main {
    public static void main(String[] args) {
        DataOutputPipe.loadAnnotatedModules();
        Register ourRegister = RegisterHandler.pullAndGetNewRegister();
        RegisterHandler.bindRegister("ourID", ourRegister.getRegisterId());
        Foo foo = ourRegister.fetchAndGetModuleFromPipe(Foo.class.getName());
        foo.setI(3);
        ourRegister.pushModuleToRegister(foo);
    }
}
```

Now, every other procedure (here represented via the class Test) that uses this exact same Register, will be provided with the updated foo-object:

```Java
public class Test {
    public void test() {
        Register register = RegisterHandler.getRegisterForId("ourID");
        Foo foo = register.pullModule(Foo.class.getName());
        foo.getI();
    }
}
```

Here, the call of ``` getI(); ``` will result in 3.