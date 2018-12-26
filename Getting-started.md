Environmentalist.js is an app you need to setup manually to use it with Slack.
That means you would need to do the following steps:

1. Install environmentalist.js Javascript library
2. Run environmentalist.js server 
3. Provide public https access to environmentalist.js server so Slack can access it
4. Create a Slack app within your Slack account and setup Slash commands to use environmentalist.js commands

## Install environmentalist.js Javascript library

Installing the library is easy. All you need to to is run following in your JS project folder:

`npm install environmentalist.js`

Once library is installed, this example in ES6 javascript code shows how to run the app.
Add following code example to test.js file.

``` javascript
let environmentalist = require("environmentalist.js");

const environments = [ "production", "staging1", "staging2", "staging3"];
const serverPort = 8889;
const slackAuthHeader = 'Bearer xoxp-11111111-22222222-33333333-999999999999';

let config = new environmentalist.Configuration(environments, serverPort, slackAuthHeader);
environmentalist.App.init(config);
```
Slack auth header in code can be retrieved from Slack app you will build, which you can check out later withing getting started article.

Now you can run the code example by executing `node test.js` command. You should see a welcome message.
You can try out environmentalist.js by running for example following command:

``` shell
curl -X POST localhost:8889/slack/status -H "Content-Type: application/json"
```
This should return environments status on your machine. Let's setup Slack to use environmentalist.js