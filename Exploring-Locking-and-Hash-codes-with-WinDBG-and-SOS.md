# About

In this article, we're going to find out how `Object Header` is used for synchronization and hashcode storage. We are going to use a simple `c#` app. We're going to use WinDBG debugger together with `sos` extension.

```csharp
using System;

namespace TestProfiler
{
    class SyncClass
    {
    }

    class Program
    {
        static void Main(string[] args)
        {
            var x = new SyncClass();
            // Console.WriteLine(x.GetHashCode());

            lock (x)
            {
                Console.WriteLine("Locked");
               // var p = x.GetHashCode();
               // Console.WriteLine(p);
            }

            Console.WriteLine("Unlocked");
        }
    }
}
```

Let's get started.

# Object Layout

As we know, every reference type in .net has the following layout on the managed heap

![Layout](https://habrastorage.org/webt/vr/p9/pz/vrp9pzrp7gclrthnistslmvxnfg.png "Logo Title Text 1")

Object Reference aks `Type Handle` is a pointer to the `Method Table` pointer.
Before `Method Table`, with negative 4 bytes offset, there's a data structure called `Object Header` or `syncblk`.

# Synchronization

Let’s start with setting a breakpoint inside the Main method on line 15, right after an instance of `SyncClass` has been created.

```powershell
0:000> !bpmd Program.cs:15
0:000> g
```

Then we dump the heap trying to find the address of the created instance

```powershell
0:000> !DumpHeap -type SyncClass
Address     MT          Size
02f62440    012c4dc8    12
Total 1 objects
```

The output shows that a single instance of `SyncClass` class exists in the heap.
Address column is a `Type Handle` - a pointer to the `Method Table`.

Let’s dump the `Object Header` together with `Type Handle`.

```cmd
0:000> dd 02f62440 - 4 L2
       00000000 012c4dc8
```

* the first 8 bits represent the `Object Header` which is empty (all bits set to zero)
* the second 8 bits are a pointer to the `Method Table`

As we see, the `Object Header` is zeroed which means that neither the object was for synchronization nor the `GetHashCode()` method was called.

Now we can proceed and use the object in the lock statement, so we’re setting a breakpoint on line 21 inside the `lock` block

```powershell
0:000> !bpmd Program.cs:21
0:000> g
```

and dump `Object Header` together with `Type Handle` again

```
0:000> dd 02f62440 - 4 L2
       00000001 012c4dc8
```

Now the `Object Header` has a bit set to 1 indicating that the object is being used for sync.

When sync happens, the CLR can either creates a *thin lock* or an OS *sync block*. *Thin lock* is an optimization and it’s used when, for example, there’s no other thread accessing the locked resource.

We can check existing *OS sync blocks* by

```powershell
0:000> !SyncBlk
Total           0
```

which shows that no sync blocks were created.

Now let's check for *thin locks*

```powershell
0:000> !DumpHeap -thinlock
Address         MT             Size
02fe2440        012c4dc8       12       ThinLock owner 1 (010fa288) Recursive 0
Found 1 objects.
```

which shows that a *thin lock* was created by the CLR.

Next, we leave the `lock` block and examine `Object Header` once again

```
0:000> !bpmd Program.cs:23
0:000> g
0:000> dd 02f62440 - 4 L2
       00000000 012c4dc8
```

As we can see, now the `Object Header` is zeroed again which means the object is no longer used for sync.

# Hashcode

`Object Header` may be used not only for sync purposes but also it can store an object’s hash code.

Let’s modify the program and call the `GetHashCode()` method twice: outside and inside the `lock` statement.

```csharp
using System;

namespace TestProfiler
{
    class SyncClass
    {
    }

    class Program
    {
        static void Main(string[] args)
        {
            var x = new SyncClass();
            Console.WriteLine(x.GetHashCode());

            lock (x)
            {
                Console.WriteLine("Locked");
                var p = x.GetHashCode();
                Console.WriteLine(p);
            }

            Console.WriteLine("Unlocked");
        }
    }
}
```

Set a breakpoint after the first `GetHashCode()` method was called.

```powershell
0:000> !bpmd Program.cs:16
0:000> g
```

In the console, we see that the object's hash code is equal to 46104728.
The binary representation of this value is

```
10101111111000000010011000
```

Repeat the same steps to dump the object's `Object Header` and `Type Handle`.


```powershell
0:000> !DumpHeap -type SyncClass
Address        MT              Size
02852440        00a04dc8        12
0:000> dd 02852440 - 4 L2
       0ebf8098 00a04dc8
```

The first 8 bits aren't zero and have a value, let's find out what it is but first convert the value into binary

```
.formats 0ebf8098
Evaluate expression:
  Hex:     0ebf8098
  Binary:  00001110 10111111 10000000 10011000
```

Let's compare binary representations of the value we see in the console and the value we dumped from the `Object Header`.

000000 **10 10111111 10000000 10011000** - Console

000011 **10 10111111 10000000 10011000** - Header

 We can clearly see that the hashcode presents in the `Object Header`

 So far we determined that the `OH` might be used for sync or store a hashcode. It's time to move on to the most interesting part. What happens when we call the `GetHashCode()` method inside the `lock`?

Let's find out!

 # GetHashCode() and Locking

 Let's set a breakpoint on line 19 inside the `lock` and dump `Object Header` and `Type Handle`

```
0:000> !bpmd Program.cs:19
0:000> g
0:000> dd 02852440-4 L2
       08000001 00a04dc8
0:000> .formats 08000001
Evaluate expression:
Binary:  00001000 00000000 00000000 00000001
```

Interesting, the hashcode is gone and new flags have been set. As we already remember, last bit set to 1 indicates that the object is being used for sync. Keeping in mind the two types of sync mechanisms (thin lock and sync block) we can find out what the other bit set to 1 means. Let's check for a thin lock first

```powershell
0:000>  !DumpHeap -thinlock
 Address       MT     Size
Found 0 objects.
```

and then check for OS sync blocks

```powershell
0:000> !SyncBlk
Index SyncBlock MonitorHeld Recursion Owning    Thread  Info    SyncBlock   Owner
    1 00a8e9bc            1         1 00a6a2b8  2688    0       02852440    TestProfiler.SyncClass
-----------------------------
Total           1
Free            0
```

A sync block has been created. The only difference with the first example is that we called `GetHashCode()` method prior to entering the `lock`.

Now let's invoke the `GetHashCode()` inside the `lock` and examine the `Object Header`

```
0:000> !bpmd Program.cs:21
0:000> g
0:000> dd 02852440-4 L2
       08000001 00a04dc8
```

Nothing has changed, the `Object Header` is intact, hashcode value is displayed in the console though. So where is it stored?
Maybe the value was moved to the sync block? Let's check it by dumping the sync block's memory.
But first, let's convert the hashcode value we have in the console to the hex format

```powershell
0:000> .formats 0n46104728
Evaluate expression:
Hex:     02bf8098
```

Now dump the sync block's memory

```powershell
0:000> dd 00a8e9bc
00a8e9bc  00000001 00000001 00a6a2b8 00000000
00a8e9cc  80000001 ffffffff 00000000 00000000
00a8e9dc  00000000 00000000 00000000 02bf8098
```

The last 4 bytes are the value of the object's hashcode. This means that when an OS sync block is created, the hashcode value is transferred and stored in its memory.