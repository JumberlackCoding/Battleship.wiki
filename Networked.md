# Networking and How It's Done

### Basics

The idea behind networking is to allow people to play together.  Yay!  With a networked version of battleship, friends can play with each other in games that are 100% cheat proof _(at least you can't cheat by looking at your opponent's board... if you find a bug to abuse, that's a different story)_.

### What We Accomplished

We have managed to get two players into the same server successfully!  First step is the biggest.  Next steps are to get instances from different computers into the same server as opposed to two localhost instances... which kind of defeats the purpose of preventing you from looking at each others' boards/screens.

### Customized

At first, we used the generic built it components of UNet to create and manage the server, as well as to synchronize the players and pieces.  We then created our own versions of those components via C# scripts in order to customize them to suit our needs.

We also started using some new attributes I'd never gotten the join of working with before.
```C#
[Command]
void test();

[ClientCallback]
void another();
```