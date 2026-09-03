# jsbot Library Reference
`jsbot.ai`:
```js
jsbot.ai(input, "hello", "Hello! 👋"); // The first parameter is the user input, second parameter is what was expected, and the third is the bot's response.
// Basically: If the input contains what was expected, then respond.
```
`JSimple.math`:
```js
jsbot.cmd(input, "help", () => {
  return "Command 'help' was run";
}) // The first parameter is the user input, second parameter is the command name, and the third parameter is what the command does.
// Basically: If the input is a forward-slash then the command name, then run code from the third parameter.
```
`jsbot.config`:
```js
jsbot.config.unknownMsg = "I am not coded to respond to that prompt." // If the input is not coded in, it will respond with this.
jsbot.config.unknownMsg = ["What?", "I do not understand."]; // If the input is not coded in, jsbot will pick one of these to send.
jsbot.config.name = "My bot, made with jsbot" // The name for the bot in responses
jsbot.config.saveMemories = true // (NOT IMPLEMENTED YET) A boolean determining if the bot should remember arbitrary information.
```