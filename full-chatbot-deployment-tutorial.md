
Part I : Get Started:
//////////////////////////////////////

Let's see how we can setup a self hosted chatbot in a few minutes using open-intent:

first install open-intent globally with npm :

	`npm install -g open-intent`

now you can use open-intent to create a chatbot project. Let's say your bot functionality is to respond to a user greeting with "Hello world!".
That goes like this :

	`open-intent project create hello_world`

You eventually would like to connect your bot to messenger right?
Let's pass the parameters to open-intent so it can interact with the facebook API:

	`open-intent project configure hello_world`
	`//The command line interface guides you in specifying the different variables for the chatbot configuration`

Let's test our setup with the default example bot:

`	open-intent project start hello_world`
	`//The chatbot opens a prompt so you can test it on the command line, and also listens up for http requests on port 8080`

Now we're ready to get down to business! 

Part II : Hello World bot:
////////////////////////////////////////

With open-intent you have three resource files to provide to describe the logic of your bot.

	`These are located in path/to/your/project/res`

Let's start with the OIML file. It's designed to be a conversation script for your bot :
A basic greeting interaction looks like this in OIML :

`	{`
	    `@start`
 		`-Hello Bob!`
		`-Hi there!`
	    `@end		`
	`}`

This represents a simple bot which can greet the user saying "Hello Bob!" with a "Hi there!".
The { and } delimit the scope of an interaction, and @start and @end markups define a state for the chatbot to be in;

As is the chatbot is not functional, because it isn't mean to match exact sentences, but categories of words (entities) combined together (in intents).
so for example if we know two types of greetings : "Hi", and "Hello",

we can define an entity greeting in our dictionary as follows, and an entity for our bot name:

`	{`
		`"greetings": `
			`{"Hello": ["Hi"]},`
		`"botname":`
			`{"Bob": ["Bobby"]}`
	`}`

As we see "Hi" is wrapped in an array corresponding to "Hello", this array is for aliases of the key term, all of the synonyms of the term can go in this array.

all "terms" of an "entity" are meant to be interchangeable in a sentence.
Let's go back to our script:

`	{`
	    `@start`
 		`-Hello Bob!`
		`-Hi there!`
	    `@end		`
	`}`

What the chatbot detects here is not the particular sentence "Hello Bob!" but the succession of entities : [greeting] [botname].
So when you interact with the bot, you can either say "Hi Bob!", "Hello Bob" or "Hi Bobby", to trigger the reaction "Hi there!" how cool is that?

Part III: The time bot:
//////////////////////////////////////////

Now that we've seen how to use the setup to build a very basic hello world bot, 
let's see how we can introduce real logic into our bot. 
For that, let's build a bot that can answer two user requests: 

-the time of day
-the day of the week

for this task our dictionary will look like this :

`	{ `
	    `"entities": `
	    `{ `
		`"@greetings": { `
		    `"Hello": ["Hi"],`
		    `"Hey": []`
		`},`
		`"@time": {`
		    `"time": []`
		`},`
		`"@day": {`
		    `"day": [] `
		`}`
	    `} `
	`}`

So let's see what a typical exchange with our bot would look like in oiml: 

`	{`
	`@root_state`
	    `-Hello`
	    `-Hello, I can tell you what time it is if you ask.`
	    `-What time is it?`
	    `-It is _.`
	`@end_state`
	`}`

Wait, what if after the greeting, we would like to ask the day of the week instead of the time? 
We have to branch after the first exchange, and describe another interaction, which can be done as follows:

`	{`
	`@root_state`
	    `-Hello`
	    `-Hello, I can tell you what time it is if you ask.`
	`@wait_question`
	    `-What time is it?`
	    `-It is now.`
	`@end_state`
	`}`

	`{`
	`@wait_question`
	    `-What day of the week is it today?`
	    `-It is today.`
	`@end_state`
	`}`

Okay. For now our bot can only reply with the hardcoded sentences that we provide him, not very useful is it?
To provide dynamic data into our replies, we have to call actions, described in the file 

	project/res/user_defined_actions.js

for our example the action can be to get the time, so let's define it in our file:

`	function getDateTime() {`
	    `return new Date().toString().substring(16,24);`
	`}`

	`module.exports = {`
	    `'#get_time': function(intentVariables, sessionId, next) {`
		`var replyVariables = {};`
		`replyVariables['0'] = getDateTime();`
		`next(replyVariables);`
	    `}`
	`};`

So what happens here is we define a function which takes three arguments: 

	-intentVariables : these are the entities parsed in the sentence received by the bot. In our example, for the greeting, we would have 
         "Hello" in intentVariables["@greeting0"].

	-sessionId : The identifier for the user interacting with the chatbot. It is the messengerId in the case of facebook messenger.

	-next: The function to call to insure that the chatbot knows the user_action finished. Especially useful when performing asynchronous 
	actions, like querying a database.

Now let's get back to our script.txt, we have to specify when our chatbot uses the action we defined above.
Just place the action id between the user inquiry and the bot reply, and place the placeHolder "_" where you would like the first reply variable (replyvariables["0"])
to be replaced : 

`	{`
	`@root_state`
	    `-Hello`
	    `-Hello, I can tell you what time it is if you ask.`
	`@wait_question`
	    `-What time is it?`
	        `#get_time`
	    `-It is _.`
	`@end_state`
	`}`

	`{`
	`@wait_question`
	    `-What day of the week is it today?`
	    `-It is today.`
	`@end_state`
	`}`

if we add the day functionality our three files now look like this:

	`project/res/dictionary.json:`

	`{ `
	    `"entities": `
	    `{ `
		`"@greetings": { `
		    `"Hello": ["Hi"],`
		    `"Hey": []`
		`},`
		`"@time": {`
		    `"time": []`
		`},`
		`"@day": {`
		    `"day": [] `
		`}`
	    `} `
	`}`

	
	`project/res/user_actions.json:`

	`function getDateTime() {`
	    `return new Date().toString().substring(16,24);`
	`}`

	`function getDay() {`
	    `return new Date().toString().substring(16,24);`
	`}`

	`module.exports = {`
	    `'#get_time': function(intentVariables, sessionId, next) {`
		`var replyVariables = {};`
		`replyVariables['0'] = getDateTime();`
		`next(replyVariables);`
	    `},`
	    `'#get_day': function(intentVariables, sessionId, next) {`
		`var replyVariables = {};`
		`replyVariables['0'] = getDay();`
		`next(replyVariables);`
	    `}`
	`};`


	`project/res/script.txt`

	`{`
	`@root_state`
	    `-Hello`
	    `-Hello, I can tell you what time it is if you ask.`
	`@wait_question`
	    `-What time is it?`
	        `#get_time`
	    `-It is _.`
	`@end_state`
	`}`

	`{`
	`@wait_question`
	    `-What day of the week is it today?`
	    `-It is today.`
	`@end_state`
	`}`


Part IV: Setup on heroku :
///////////////////////////////////////

Once you have created this application, deploying to heroku is as simple as :

`heroku login //login with your heroku credentials`
`git init`
`./heroku_create`
`git commit -m "initial commit"`
`git push heroku master //make an initial push so heroku detects node configuration`

