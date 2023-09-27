## Installation

To install Charm, download and unzip [the Charm repository](https://github.com/tim-hardcastle/Charm), then [install Go](https://go.dev/doc/install), and then in your terminal go into the main `Charm` folder and `go build`. You now have a working copy of Charm which can be run with `.\charm`; the first time you do this it will take a second or two to build some auxiliary files.

And then you will see something like this in your terminal:

```
  ╔═══════════♥═══════════╗
  ║  Charm version 0.4.x  ║
  ╚═══════════♥═══════════╝

→ 
```

This is a REPL. Even though no service is running, it will still evaluate expressions in Charm.

```
→ 2 + 2
4
→ len "petunia"
7
→
```

## How best to use Charm

We have supplied Charm with a VSCode extension which highlights Charm code and takes care of indentation for you. You can add this to VSCode by copying the `charm-highlighter` folder of the distribution to your `<user home>/.vscode/extensions` folder. If VSCode is already running, it may be necessary to restart it.

We intend to add support for other editors, but until then, the best way to code in Charm is probably to edit your scripts in VSCode while running Charm in a terminal in the bottom panel; your tastes may of course differ.

If you are using VSCode for the first time, note that it ships with autosave turned off. We recommend that you turn it on.