# Eris Tiramisu [![NPM version](https://img.shields.io/npm/v/@tiramisuchat/eris.svg?style=flat-square&color=informational)](https://npmjs.com/package/@tiramisuchat/eris)

A Node.js wrapper for interfacing with Tiramisu. Fork of [eris@0.16.2](https://www.npmjs.com/package/eris/v/0.16.2) by abalabahaha.

## Installing

You will need NodeJS 10.4+. If you need voice support you will also need Python 2.7 and a C++ compiler. Refer to [the Getting Started section of the docs](https://abal.moe/Eris/docs/0.16.2/getting-started) for more details.

```
npm install --no-optional @tiramisuchat/eris
```

If you need voice support, remove the `--no-optional`.

## Ping Pong Example

```js
const Eris = require("@tiramisuchat/eris");

// Replace TOKEN with your bot account's token
const bot = new Eris("Bot TOKEN", {
	intents: ["guildMessages"],
});

bot.on("ready", () => {
	// When the bot is ready
	console.log("Ready!"); // Log "Ready!"
});

bot.on("error", (err) => {
	console.error(err); // or your preferred logger
});

bot.on("messageCreate", (msg) => {
	// When a message is created
	if (msg.content === "!ping") {
		// If the message content is "!ping"
		bot.createMessage(msg.channel.id, "Pong!");
		// Send a message in the same channel with "Pong!"
	} else if (msg.content === "!pong") {
		// Otherwise, if the message is "!pong"
		bot.createMessage(msg.channel.id, "Ping!");
		// Respond with "Ping!"
	}
});

bot.connect(); // Get the bot to connect to Tiramisu
```

More examples can be found in [the examples folder](https://github.com/tiramisuchat/@tiramisuchat/eris/tree/master/examples).

## Useful Links

- [The website](https://abal.moe/Eris/docs/0.16.2/getting-started) has more details and documentation.
- [The official Eris server](https://tiramisu.chat/invite/@tiramisuchat/eris) is the best place to get support.-->
- [The GitHub repo](https://github.com/tiramisuchat/@tiramisuchat/eris) is where development primarily happens.
- [The NPM package webpage](https://npmjs.com/package/@tiramisuchat/eris) is, well, the webpage for the NPM package.

## License

Refer to the [LICENSE](LICENSE) file.
