# The fourth step: Sharing objects

With "sharing objects" is meant, to present any given Register with a new instance.  
This is pretty straight forward. You can push an object to a Register. This looks something like this:

```Java 
public class Main {
    public static void main(String[] args) {
        // Again, before we can do anything, we have to pull a new Register
        Register ourRegister = RegisterHandler.pullAndGetNewRegister();
        // And also we have to get and alter a class
        Foo foo = ourRegister.fetchAndGetModuleFromPipe(Foo.class.getName());
        foo.setI(3);
        // Now we have 2 options
        // 1. We use it's original Name
        ourRegister.pushModuleToPipe(foo);
        // 2. Use a custom Name
        ourRegister.pushModuleToPipe("myName", foo);
    }
}
```

The 2nd approach is a bit tricky. Since you could declare it any way you wanted, you would not be type-safe. This comes in handy, if you want to have a certain object appear more than once inside this Register, but you can not be certain, which class hides behind this name. So you might get a ClassCastException.

[__NOTE__]: The first approach is overriding the existing object inside the Register!