# How do I log Minecraft with this monst- Library?
**Before starting, logging requires a mod name set.**

**If you haven't already, read the page [here](https://github.com/TheDreamer123/OLABML/wiki/Mod-name#what-about-my-mods-name)!**

**Got it? Great (or maybe not)! Back to the tutorial!**

**Quite simple, my friend! Simply write Brainfuck code that when executed looks something like this:**

`LOG message="Your log message goes here.";`

**When logging, the LOG command can take 2 parameters:**
* **`message` - The message to be sent to the log;**
* **`type`- The type of log to be sent.**

    **The type is optional (so is the message but you don't want an empty log, do you?) and can take any of the following values:**
    * **`info` - For an information log;**
    * **`warn` - For a warning log;**
    * **`error` - For an error log.**

# I am not seeing any examples...
**Jeez, here, let's say you want to log `Hello World!` as a `warning`.**

**Your code should look something like this:**

```brainfuck
-[------->+<]>+++.+++.--------.+[->++++<]>.+[----->+<]>.--------.[--->+<]>----..++[->+++<]>++.++++++
.--.-[++++>-----<]>.+[-->+<]>+++.++[->++<]>.-[->+++++<]>++.+++++++..+++.[--->+<]>-----.---[->+++<]>
.-[--->+<]>---.+++.------.--------.-[--->+<]>.+.--.---[->++++<]>.+++++.---------.-----------
.-[++++>-----<]>.+[-->+<]>+++.[-->+++++++<]>.-[->+++<]>-.--[--->+<]>---.----.--[++>---<]>.[----->+<]>+.
```

**Which when compiled, would translate to something like:**

`LOG message="Hello World!" type="warn";`

**And that's it! Congratulations (please stop here)! You just logged Minecraft by using Brainfuck!**