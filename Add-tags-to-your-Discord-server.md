## Step 1: Add the bot

Add [Assyst Bot 🤖](https://jacher.io/assyst 'Add Assyst') to your Discord server.

## Step 2: Add one of our tags

Execute one of the following commands:

### Experiments API

**Description:** Search & get Discord's experiments informations - this script may be difficult to use.

Execute this command (change both "`tag_name`" as you want):
```js
-t create tag_name {js:
{download:https://raw.githubusercontent.com/discordexperimenthub/assyst-tags/main/experiments-api.js.js}
experimentsAPI('tag_name', '{args}');
}
```

### Experiment Rollout

**Description:** See Discord's features availability & requirements.

Execute this command (change both "`tag_name`" as you want):
```js
-t create tag_name {js: 
{download:https://raw.githubusercontent.com/discordexperimenthub/assyst-tags/main/experiment-rollout.js} 
experimentRollout('tag_name', '{tryarg:0}');
}
```

## Clarifications

* `tag_name` cannot contain space. "` `" ❌