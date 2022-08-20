The purpose of this page is to give an overview of the basics of this mod, from writing your first script to loading it in the game. At the end of this tutorial, you will have learned how to create a script that prints “Hello World!” in the chat and run it.

This tutorial assumes that a world named World1 already exists in the game.

# Step #1: Setup
In order for scripts to be loadable from the game, you need to create a `mccode` directory within the world’s directory (`saves/World1`). Any script file from this directory will be loadable from the game.

# Step #2: Write a script
Now that you have a `mccode` directory, you can write your first script. Scripts are written in text files with the `.mccode` extension and placed within the `mccode` directory.

Create a file name `my_script.mccode` and put the following code inside it:
```py
# My first script!
print("@a", "Hello World");
```
That’s it!

The `print` function simply displays a message in the chat. The first parameter must be a valid [player selector](https://minecraft.fandom.com/wiki/Target_selectors) that specifies the players that will see the message (in our example, all players will see it). All remaining parameters constitute the message to display.

All instructions must end with a semi-colon (`;`).

You may write comments by putting the `#` character anywhere on a line. All characters that follow this character until the line ends will be ignored.

# Step #3: Run the program
Launch Minecraft then load World1.

Once the world has loaded, execute the following command: `/program run my_script`

This will load and run the script you have just written. You should now see the phrase “Hello World!” in the game’s chat.

And that’s it, you’ve successfully written and launched your first script.

Other tutorials are available on [this page](./Tutorials). For the full language documentation, see [this page](./User-Documentation).