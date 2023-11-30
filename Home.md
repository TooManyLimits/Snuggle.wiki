## Welcome to the Snuggle wiki!

This wiki serves primarily as a place for new users to learn how the language works.
There will also be more detailed and thorough documentation later on.

It's recommended that you already know a programming language, so that common terms such as variables won't need to be explained in detail. Snuggle incorporates aspects from a variety of other languages, with Java and Rust as some main inspirations, so having a decent foothold in those languages is helpful (but not necessary).

If you want to just jump in, check out the [Snuggle Basics](https://github.com/TooManyLimits/Snuggle/wiki/Snuggle%20Basics). If you want a bit more background info about some of the decisions behind the language's inception, read on.

### Why was Snuggle created?

The original idea behind the creation of Snuggle was born from a problem related to modding Minecraft. There are a variety of mods for Minecraft which use embeddable scripting languages, with the most popular being Lua. One mod that I helped develop was implemented using [LuaJ](https://github.com/luaj/luaj), a runtime for Lua on the JVM.
However, I encountered a couple of problems with using Lua in Java:
- Running Lua is a fair bit slower than running Java. Even if you compile it to JVM bytecode instead of using an interpreter, Lua's semantics and structure are not extremely favorable for the JVM, what with Lua being a highly dynamic language.
- It's also difficult to create code that seamlessly interacts between the enclosing Java program and the Lua program. Because the structure and semantics of the two languages are very different, bridging code and interactions between them is needlessly difficult.

My goal with creating Snuggle is to solve these problems. 

### How does it solve these problems?

- Snuggle is statically typed and compiles to JVM bytecode, meaning there isn't unnecessary slowdown from running an interpreter, or from extremely dynamic structure in the language's semantics (particularly metatables in Lua's case, as well as dynamic dispatch in general).
- Snuggle adopts certain design patterns in order to keep closer and interoperable with Java code; for example, it includes inheritance, and manages operator overloading as just being regular method calls, because Java does not have special operator overloading.

However, Snuggle also does its best to walk the line between feeling like Java/Rust and feeling like a scripting language. It tries to keep syntax short, with operator overloads and expression-based syntax, while still allowing a good deal of type flexibility by using a duck-typed generic system, similar in nature to C++'s templates.

Overall, I hope that I've succeeded in these goals. If you have things to recommend, for the language or for this wiki, I'd be happy to hear them in the \#snuggle channel of the [r/ProgrammingLanguages discord](https://discord.gg/CDzbW2CfQx).
