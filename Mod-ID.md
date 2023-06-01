# What about my mod's ID?
**No need to worry about that, for this hellspawn provides a way to get your mod's ID working with Brainfuck.**

**This command is only required if you decide to add `ITEMS` and `BLOCKS` and only if you decide not to put your mod's id right on their name.**

**With that out of the way, let's learn how to use the `MODID` command.**

**When registering your mod's ID, you want your compiled code to look something like:**

**`MODID id="your-mod-id";`**

**The `MODID` command can only take one parameter, `id`.**

# No example?
**FINE, let's say your mod's ID is `brainfuck-mod`.**

**Your code should look something like this:**

```brainfuck
++[---------->+<]>.++.-----------.+++++.-----.[-->+<]>--.-[--->++<]>-.
-----.[++++>-----<]>.+[-->+<]>+++.-[->+++<]>-.[--->+<]>----.+++[->+++<]>++
.++++++++.+++++.--------.-[--->+<]>--.+[->+++<]>+.++++++++.+++[----->++<]>+
.-[-->+++++<]>-.++.-----------.-[--->+<]>+.[----->+<]>+.
```

**Which when compiled, would translate to something like:**

`MODID id="brainfuck-mod";`

**And congratulations! Your Brainfuck mod now has an ID it can use!**