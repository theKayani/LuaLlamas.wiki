# Lua Llamas

Below is a brief summary of the various environments and objects available to the Plugin user.

## Environments

There are currently two different Lua environments available. They have different triggers and different functions/variables accessible to them.

#### Command Line
One of these environments is created via the command line using the `/lua` command. This will take whatever book is currently in the player's hand, read page by page and execute it as a Lua program.

_This can be expanded to be executed by a command block maybe by supplying a URL or local file to pull the Lua code from._

#### Generated Llama
Another way an environment is created is via throwing a Nether Star on top of a Chest. The Chest should contain written (or writable) books with Lua programs in them. These Lua programs can control the Llama in various ways.

## Userdata Objects

`-- TODO`