Environmentalist.js is an app you need to setup manually to use it with Slack.
That means you would need to do the following steps:

1. Install environmentalist.js Javascript library
2. Run environmentalist.js server and provide public https access to it so Slack can access it
3. Create a Slack app within your Slack account and setup Slash commands to use environmentalist.js commands

## Install environmentalist.js Javascript library

Installing the library is easy. All you need to to is run following in your JS project folder:

`npm install environmentalist.js`

Once library is installed, this example in ES6 javascript code shows how to run the app.
Create it in for example test.js file.

``` javascript
let environmentalist = require("environmentalist.js");

const environments = [ "production", "staging1", "staging2", "staging3"];
const serverPort = 8889;
const slackAuthHeader = 'Bearer xoxp-11111111-22222222-33333333-999999999999';

let config = new environmentalist.Configuration(environments, serverPort, slackAuthHeader);
environmentalist.App.init(config);
```
Slack auth header can be retrieved from Slack app you will build, which you can check out later withing getting started article.
Then you can run it by executing `node test.js` command. You should get a welcome message:

```
Welcome to Environmentalist
Environmentalist listening at: http://localhost:8889
```
You can try out environmentalist.js by running for example following command:

``` shell
curl -X POST localhost:8889/slack/status -H "Content-Type: application/json"
```

This should return environments status on your machine.