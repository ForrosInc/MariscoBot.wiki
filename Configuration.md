# Youtube
```javascript
var optsyt = {
  maxResults: 1,
  key: 'YTKeyHere'
};
```

```maxResults: $x``` should always be 1 except for debugging.
```key: $x``` should contain the Youtube Search API key.
# Language
```javascript
const SPANISH = 0;
const ENGLISH = 1;
var LANG = SPANISH;
```
```var LANG = $x``` should be set to a constant representing the array index that your language uses. By default, this is 0 for Spanish and 1 for English.

## Language per Guild
```javascript
//if (msg.guild.id === "guildidhere") let LANG = 1;
if (msg.content === "/dumpguildid") console.log("Guild ID is " + msg.guild.id + "\n");
```
By default, this is disabled. If used, it should be configured such that ```"guildidhere"``` is the ID provided by ```"/dumpguildid"``` and ```LANG``` is set to whatever language should be used with that guild instead of the default.

# Discord bot API
```javascript
client.login('Discord key Here');
```
```Discord key Here``` should be set to your bot's API key.
