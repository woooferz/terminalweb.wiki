All the functionality is done in `/js/main.js`, so we'll need to edit that to implement more commands, remove commands or edit existing commands.

## Add a new simple command
The command handler, the command handler is simple it will take the entered text, read it, and do something. You'll see inbuilt command there, but to add a new one you'll have to add a case in the switch statement.
```js
...
function commandHandler(command, cmdline = true) {
  if (cmdline) addCommandLine();
  backIndex = 0;

  switch (command) {
  
  ...
  }
...
}
...
```

The following command will say "Hello, World!", when the command "newcmd" is run.
```js
case "newcmd": // Check if command is "newcmd"
  addLine("Hello, World!"); // Print out "Hello, World!"
  break; // Make sure the switch ends
```

After adding that it should look something like this.

```js
...
function commandHandler(command, cmdline = true) {
  if (cmdline) addCommandLine();
  backIndex = 0;

  switch (command) {
    case "newcmd": // Check if command is "newcmd"
      addLine("Hello, World!"); // Print out "Hello, World!"
      break; // Make sure the switch ends
    ...
  }
...
}
...
```