# Working with the Register

To understand the Register, just think about it drawer.  
After you bought and installed it, is empty. You can put stuff into it and everyone else can access them.  

To fill our "drawer", the Register, we have put objects into it. Here we can use different Routs.

## 1: Objects from the DataOutputPipe.

The Register comes with the DataOutputPipe already installed. To access any object from it, you can use the "__\*FromPipe__" methods. If you want to do this, keep in mind that the DataOutputPipe has to have access to these objects. Some code:

```Java
public class Main {
    public static void main(String[] args) {
        // First we pull a plain new register.
        Register register = RegisterHandler.pullAndGetNewRegister();
        // Now we can start to get Objects 
        // To directly get it and have it returned, we can call this.
        // The difference between the pull and fetch will be explained later.
        Foo foo = register.pullAndGetModuleFromPipe(Foo.class.getName());
        // or we could call this:
        Foo foo2 = register.pullAndGetModuleFromPipe(Foo.class.getName());
        // If we just want to pull an object to the Register, we could use this:
        register.pullModuleFromPipe(Foo.class.getName());
        // or
        register.fetchModuleFromPipe(Foo.class.getName());
        // These 2 approaches will not return the classes.
        // However, the Register would now contain them.
    }
}
```

The only real difference between [pull/fetch]ModuleFromPipe and [pull/fetch]AndGetModuleFromPipe is the fact, that the "AndGet" method returns the object, after it has been cached inside the Register.

After you cached it, you could just use the following to get the object:

```Java
public class Main {
    public static void main(String[] args) {
        Foo foo = register.pullModule(Foo.class.getName());
    }
}
```

## 1.1 The difference between pull and fetch

In the preceding part, i talked about pull and fetch. Since the functionality appears to be nearly the same (they both get an object from the DataOutputPipe), they differ in one way:  
__pull overrides existing objects with the same name and fetch not__  
Consider the following:

First we have our infamous class Foo:  
```Java
public class Foo implements RegisterModuleInterface {

    private int  i;

    public Foo() {
        i = 0;
    }

    public int getI() {
        return i;
    }

    public void setI(int i) {
        this.i = i;
    }
}
```  

And then a Test-class. If you are not quit certain, what pushModuleToRegister does, take a peak at [4: Sharing objects](https://github.com/ThorbenKuck/RegisterHandlerFW/wiki/4:-Sharing-objects)  
```Java
public class Test {
    public void test() {
        Register register = RegisterHandler.pullAndGetNewRegister();
        Foo foo = register.pullAndGetModuleFromPipe(Foo.class.getName());
        System.out.println(foo.getI());
        foo.setI(3);
        System.out.println(foo.getI());
        register.pushModuleToRegister(foo);
        Foo foo2 = register.fetchAndGetModuleFromPipe(Foo.class.getName());
        System.out.println(foo2.getI());
        Foo foo3 = register.pullAndGetModuleFromPipe(Foo.class.getName());
        System.out.println(foo3.getI());
    }
}
```
The output would be the following:

> 0  
3  
3  
0  

If we use fetchAndGetModuleFromPipe, we do not override any existing instances inside the register. But as soon, as we use pullAndGetModuleFromPipe, our instance is overridden with a plain new instance of Foo.

## 2: Custom objects

As you might have noticed at this point, the objects are only saved using a String (for example __Foo.class.getName()__). Because of this, you can safe the same object multiple times, using different names. But you can also work with custom objects, which are not presented by the DataOutputPipe.

So, if we shared a instance of the class "UberFoo", we make it pull'able from the Register. But! It would not be accessible via the DataOutputPipe. So we could now call ``` UberFoo uberFoo = register.pullModule(UberFoo.class.getName()); ``` or, if the object has been shared using the name "blabla" ``` UberFoo uberFoo = register.pullModule("blabla"); ```

You would basically be restricted to use only the following methods:  
* pullModule()  
* pushModuleToRegister()  
If you want to know more about pushing objects to Registers, you can continue reading at [4: Sharing objects](https://github.com/ThorbenKuck/RegisterHandlerFW/wiki/4:-Sharing-objects).