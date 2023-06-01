# What about my mod's name?
**Fret not my guy! The library allows you to give your Brainfuck mod a name!**

**Before continuing, I must warn, this name is only used with the `LOG` command, see the next page to learn how to use it.**

**Now, the good stuff, to add your mod's name to a script your compiled code has to look something like:**

**`NAME name="Your mod's name goes here.";`**

**The `NAME` command can only take one parameter, and that is `name`**

# Example. Now.
**Okay, okay, let's say your mod's name is `Brainfuck Mod`.**

**Your code should look something like this:**

```brainfuck
-[--->+<]>-------.-------------.++++++++++++.--------.-[-->+<]>--.+[----->+<]>+
.-------------.++++++++++++.--------.-[++++>-----<]>.+[-->+<]>+++.-[->++<]>.---[----->+<]>-
.+++[->+++<]>++.++++++++.+++++.--------.-[--->+<]>--.+[->+++<]>+.++++++++.-[++>---<]>+.++++++[->++<]>+
.[--->+<]>.-----------.-[--->+<]>+.[----->+<]>+.
```

**Which when compiled, would translate to something like:**

`NAME name="Brainfuck Mod";`

**And that's it! Your Brainfuck mod now has a name and the log can use it!**