Historically, Forscape has handled declaration and execution exactly in order, with C/C++ style forward declaration to enable co-dependent functions.
```
alg isOdd

alg isEven(x){
    if(x ≤ 1) return x = 0
    else return isOdd(x-1)
}

alg isOdd(x){
    if(x ≤ 1) return x = 1
    else return isEven(x-1)
}
```

Strict in-order declaration requiring prototyping isn't really the vibe for a modern high level language. We would much rather be able to
```
callAheadOfDeclaration()
alg callAheadOfDeclaration() print("Look ma! No prototypes!")
```

This is a faff though, because it means we are secretly rearranging things behind the scenes, like some kind of guardian angel for the user. The actual execution will have to be something like
```
alg callAheadOfDeclaration() print("Look ma! No prototypes!")
callAheadOfDeclaration()
```

Additionally, the re-arranging needs to handle situations like
```
x = "Hello world!"
callWithInitialisedDependency()
alg callWithInitialisedDependency(){
    print(x)
}
```
```
callWithUninitialisedDependency()
x = "Hello world!"
alg callWithUninitialisedDependency(){
    print(x)
}
```
```
alg callWithUndeclaredDependency(){
    print(x)
}
x = "Hello world!"
callWithUndeclaredDependency()
```
If we were just referencing the outer scope or even capturing by reference, we could just define algorithms at the start of the block, and calculating offsets would still work out. But when capturing by value, the algorithm definition absolutely has to come after the captured variable is set
```
x = "Hello world!"
callWithInitialisedDependency()
alg callWithInitialisedDependency[x](){
    print(x)
}
```
```
callWithUninitialisedDependency()
x = "Hello world!"
alg callWithUninitialisedDependency[x](){
    print(x)
}
```
```
alg callWithUndeclaredDependency[x](){
    print(x)
}
x = "Hello world!"
callWithUndeclaredDependency()
```
One solution then is to move all algorithms to the start of the block, unless they capture by value. Is that what we want?

Well, ultimately the usage is okay if the first call comes after the last dependency from the outer scope. Figuring out when the algorithm is called is too complicated for the lexical resolution phase given that there may be codependent functions. So for the lexical resolution phase, we would tend towards just prototyping all the algorithms at the start of the block.