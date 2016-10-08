
# The second step "getting a Register"

If you want to get the full functionality of the RHFW, you have to use Register's. If you were to use the DataOutputPipe directly, you would destroy the purpose of "caching" the used object's and would change the default object, that everyone is using.

The RegisterHandler-class provides you with some functionality for getting Register's:

## 1: Pulling a new Register 

Following, i am throwing some lines of code at you:

```Java
public class Main {
    public static void main(String[] args) {
        // If you want to directly get a new Register, use this
        Register register = RegisterHandler.pullAndGetNewRegister();
        // If you do not want to get the Register directly, use this
        // You would end up with the corresponding ID, rather than the Register
        RegisterID ourID = RegisterHandler.pullNewRegister();
    }
}
```

Both of these 2 approaches create a new Register. If you were to use the 2nd approach, you would have to:

## 2: Get an existing Register

Getting an already existing Register can be accomplished via 2 ID's. The first being the direct RegisterID and the second being, the so called, "legereID" (How the legereID works, is being explained in "__3__"). Again, some code.

```Java
public class Test {
    public static void test(RegisterID registerID) {
        Register register;
        // The first approach is using the RegisterID.
        // If you were to use this approach, please not, that the RegisterID for a Register is randomly created!
        // Because of that, i want to get the RegisterID as a parameter.
        register = RegisterHandler.getRegisterForId(registerID);
        // The other approach, using the legereID, is negating the random-factor of the registerID.
        // You can bind a Register to a String.
        // After that, you can get the Register, using this String. The returned Register is exactly the same, as if you would get it via the ReisterID.
        register = RegisterHandler.getRegisterForID("our_legereID");
    }
}
```

The legereID is a tool to resolve dependencies. You can either say, i want to know the RegisterID as a parameter, which would result in the given class or method depending on the RegisterID. On the other hand, you can just say, i use a string to bind the register to, so that my class/method can be used, even without the RegisterID.

## 3: Binding

Binding a register to a certain legereID is simple. You just have to tell the RegisterHandler to bind your Register to a certain legereID.

```Java
public class Main {
    public static void main(String[] args) {
        // In this example, we first pull a new RegisterID
        RegisterID ourID = RegisterHandler.pullNewRegister();
        // We than bind it to a certain legereID.
        RegisterHandler.bindRegister("our_legereID", ourID);
    }
}
```

Binding is quit powerful and required to be done using the RegisterHandler. Upon the instantiation of a new Register, a RegisterID is created for that Register. If you were to alter this, you would alter every Register, which had been gathered via the RegisterHandler. So by preventing this, you are never presented with the internal instance of the RegisterID from any Register.

## 4: Enhancement's

#### \#1 Using registers without saving the instance.

If you don't want to safe a local instance of a Register, you could access a Register via the RegisterHandler (to get the class Foo from the Register, bound to "our_register") like that:

```Java
public class Main {
    public static void main(String[] args) {
        Foo foo = RegisterHandler.getModuleFromRegister("our_register", Foo.class.getName());
    }
}
```

You could also use the direct RegisterID for that Register, i just went with the legereID here.

#### \#2 Using templates with Register's

A Register is a way to tell the RegisterHandler to do certain things upon creating a new Register. You can automate things like  
* Adding certain classes to a Register upon instantiation.  
* Binding a Register to a legerID upon instantiation.  

Since an example would be quit long and i am lazy, i recommend to look into the example (__src.main.java.example__). The Main class uses a a class, instance of the __RegisterTemplate__-class (called "TesteTemplate").

#### \#3 Non-global registers.

If you instantiate a Register local (aka ``` Register register = new Register(); ```), you would be provided with the whole functionality of a Register. However, this would not be accessible to other procedures. So, if you wanted to share a Register, you would have to provide it as a parameter. This is sort of a "brute-force" way for providing a Register globally.