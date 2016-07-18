# The time bot

Ready to build your first bot?! Let's go!
We are going to build a bot that gives the current time to your user.

## Installing open-intent with npm

To install open-intent chatbot editor, just type:

    npm install -g open-intent

## Create the chatbot

Then create your chatbot called "time_chatbot" with the following command.

    open-intent project create time_chatbot

This will create a skeleton project in the time_chatbot/directory that contains all necessary files for you to start editing the bot with our specifications (we call it the bot model).

## Starting the chatbot

Once the chatbot is created, we must start it with:

    open-intent project start time_chatbot

This will start the chatbot and an IRC client so that you can chat with it and test it, right away.
Just say "hello" and you should start chatting with the default bot.

You're done with the default bot? Let's continue.

## Implementing the time chatbot

A chatbot is like a child to who you teach life. He does not know anything at the beginning but with your help he is gonna be smart and able to handle a whole conversation with your users.

### Filling the dictionary

First, we must teach him the concepts he will handle. In our case, we will teach him only three fairly simple concepts: greetings, time and question. That way, the bot will be able to say hello to your user and gives the time when the user asks.

Replace the content of "time_chatbot/res/dictionary.json" with the following and save the file:

    { 
        "entities": 
        { 
            "greetings": { 
                "Hello": ["Hi", "Hey", "What's up"] 
            },
            "time": {
                "time": []
            },
            "question": {
         	"what": [] 
            }
        } 
    }

You'll notice that the application restarted when you saved the file. The chatbot project is watching the model files and restart when one of them is modified so that the changes are automatically applied and you can test your bot right after the changes.

### Telling the stories

At this stage, there is something missing to test our bot: the interaction with the user (we call it the story). 
Our bot will handle a single story which is: reply when the users say "hello" and gives him or her the current time when asked.

The stories are represented in the Open-Intent Markup Language format (a.k.a. OIML) in the "time_chatbot/res/script.txt".
Replace the content of the file with the following script:

    {
    @root_state
        -Hello
            #greetings
            *Be gentle, say hello!
        -Hello, I'm Bob the bot and I can tell you what time it is if you ask.
    @ask_time_state
        -What time is it?
            #telltime
            *I don't understand what you mean...
         -It is _.
    @end_state
    }