## Purpose of the `MemoryBus` Object
Because we are in a sense creating our own "architecture" within the JVM for programs such as a Basic Interpreter to run, we have to have some sort of global mutable memory. The `MemoryBus` serves as a way to store and address multiple `MemoryObject` objects so we can achieve this global memory with proper addressing. 

## Creating and Adding `MemoryObject` objects to the Bus within a Program
The `MemoryObject` interface serves as a way for different objects extending `ROM` or `RAM` to be stored in the bus without needing to create multiple methods to support each type. The following code demonstrates creating and adding a `MemoryObject` to the `MemoryBus`.

```java
import com.alexsobiek.jbasic.memory.AddressRange;
import com.alexsobiek.jbasic.memory.MemoryBus;
import com.alexsobiek.jbasic.memory.RAM;
import com.alexsobiek.jbasic.memory.ROMInsertionException;

public class MyProgram implements Program {
    @Override
    public void onLoad(API api) {
        MemoryBus memoryBus = api.getMemoryBus();
        AddressRange range = memoryBus.add(new MyMemory());
        // If we need to know the starting address of MyMemory, we can use the AddressRange returned
        short startingAddress = range.getStart();
        // We can now poke (and peek since this is a RAM)
        try {
            memoryBus.poke(startingAddress, (byte)0x01); // Poke 0x01 into the first address of MyMemory
        } catch (ROMInsertionException e) {
            e.printStackTrace();
        }
    }
}

class MyMemory extends RAM {
    public MyMemory() {
        memory = new byte[1024]; // Allocate 1024 bytes of memory
    }
}

```
