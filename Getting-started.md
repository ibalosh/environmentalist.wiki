Environmentalist.js is an app you need to setup manually to use it with Slack.
That means you would need to do the following steps:

1. Install environmentalist.js Javascript library
2. Run environmentalist.js server 
3. Provide public https access to environmentalist.js server so Slack can access it
4. Create a Slack app within your Slack account and setup Slash commands to use environmentalist.js commands

## Install the app

Installing the library is easy. All you need to to is run following in your JS project folder:

`npm install environmentalist.js`

Once library is installed, example below written in ES6 Javascript shows how to run the app.

## Run the app

Add following code example to test.js file.

``` javascript
let environmentalist = require("environmentalist.js");

const environments = [ "production", "staging1", "staging2", "staging3"];
const serverPort = 8889;
const slackAuthHeader = 'Bearer xoxp-11111111-22222222-33333333-999999999999';

let config = new environmentalist.Configuration(environments, serverPort, slackAuthHeader);
environmentalist.App.init(config);
```
Variable `slackAuthHeader` in code can be retrieved from Slack app you will build. You can check out later in this article how to do that.

Now you can run the code example by executing `node test.js` command. You should see a welcome message.
You can try out environmentalist.js by running for example following command:

``` shell
curl -X POST localhost:8889/slack/status -H "Content-Type: application/json"
```
This should return environments status on your machine. Let's setup Slack to use environmentalist.js

## Provide public access to environmentalist.js

The server is now up and running, but you would need to also provide public https access for it, so Slack can use it. In the examples below, we will use following public app URL: 

**https://environmentalist.com**

## Create a Slack app to use with environmentalist.js app

To use the app with Slack, you would need to go to your Slack account, and create a new app at [build app url](https://api.slack.com/apps).

Once you created an app, click on Slash commands and create a new command. You will need to create 3 of them.

### Take environment command

Write the following for the take command.

* **Command:** /environment-take
* **Request URL:** https://environmentalist.com/slack/take
* **Short Description:** choose environment to take
* **Usage Hint** [environment name] [force]

### Free environment command

Write the following for the free command.

* **Command:** /environment-free
* **Request URL:** https://environmentalist.com/slack/free
* **Short Description:** choose environment to free up
* **Usage Hint** [environment name] 

### Environment status command

Write the following for the status command.

* **Command:** /environment-status
* **Request URL:** https://environmentalist.com/slack/status
* **Short Description:** list of free and taken environments 

## Finish Slack setup

Once you created Slack commands, all you need to do is install the app in Slack. You should see install App section in sidebar. When you install the app, you will receive the **OAuth Access Token** which will look something like `xoxp-11111111-22222222-33333333-999999999999` which you can use within the Javascript code example above, in slackAuthHeader variable.

You should be ready to use the app now. Check out guides how to get [status of environments](https://github.com/ibalosh/environmentalist.js/wiki/Environment-status), or how to [take](https://github.com/ibalosh/environmentalist.js/wiki/Take-environment) or [free](https://github.com/ibalosh/environmentalist.js/wiki/Free-environment) one.