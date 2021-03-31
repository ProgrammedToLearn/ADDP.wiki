# The Stack
A stack is a data structure that allows you to store and retrieve objects dynamically. The thing that makes the stack unique is that it follows the filo (First In, Last Out) philosophy, meaning that the first object to enter the stack is the last object to leave the stack.

## Why is a stack used
A stack is used when data needs to be stored and retrieved in the reverse order that they were stored. A good example of where stacks are used is a computer stack. When executing code and entering a function, the computer stores the current location on the stack, and when it is done, it pops that location so it knows where to go back to and continue execution.  
Another good example might be with UI. Imagine you enter a screen and click to go deeper, for example, from the Friends tab to a friend's profile. When you go back, you need to know where to go back to. A stack can help you out. Simply push the screens onto the stack, and when you go back, pop the top one to see what screen you should return to.

## What does a stack need in order to function
A stack needs a view things in order to do its job, and thankfully, they are easy to understand and implement.
A stack needs the following things:
* A way to push items onto the stack
* A way to pop items from the stack
* A way to peek at the top of the stack
* (optionally) A way to resize the stack

The first two should seem obvious why we'd need them. We need to be able to add and remove things from the stack. But the option to peek at the top and to resize the stack might seem a bit less obvious to some.  
Being able to peek at the top without removing it allows you to change behavior based on what is currently on top of the stack. Like with our UI example earlier, by peeking at the top, we know what screen we should show. Otherwise, we'd have to pop the current screen we are looking at and push it back when we go deeper.  
And resizing the stack allows the user to set the size of the stack preemptively without having to create a new stack.

## Implementation
### Class Definition
It is finally time to show what a stack is made of. We start by defining our stack:  
`public class Stack<T>`  
We make it generic so the user can say what type of objects should be stored.  

### Local Variables
    
    /// <summary>The initial stack size when nothing is provided by the user</summary>
    private const int INITIAL_STACK_SIZE = 5;

    /// <summary>The stack of objects</summary>
    private T[] stack;
    /// <summary>How many objects we can hold</summary>
    private int maxStackSize;

    /// <summary>Returns <see langword="true"/> if the stack contains no objects</summary>
    public bool IsEmpty => Size == 0;
    /// <summary>How many objects we are currently holding</summary>
    public int Size { get; private set; }

Like the comments explain, we have a constant field that we can use to set the initial stack size when the user doesn't provide it.  
We also have two private fields, our stack array and the current maximum number of objects we can hold in our stack. We use this to see how close we are to being full.  
Lastly, we have two public properties that allows the user to get some information. We have a boolean that shows whether we are empty or not, and an integer that tells the user how many objects we are currently holding. We are also using the size to keep track of where our "top" is.

### Constructors
    public Stack() : this(INITIAL_STACK_SIZE) { }

    /// <summary>Initializes a new stack to use with a specified number of slots</summary>
    /// <param name="InitialStackSize">How many slots to reserve in the stack</param>
    public Stack(int InitialStackSize) {
        maxStackSize = InitialStackSize;
        stack = new T[InitialStackSize];
        Size = 0;
    }