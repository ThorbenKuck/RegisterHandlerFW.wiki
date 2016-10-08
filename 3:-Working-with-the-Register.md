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

## 1.1 Difference between pull and fetch

## 2: Custom objects