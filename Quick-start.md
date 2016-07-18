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

First, we must teach him the concepts he will handle. In our case, we will teach him only three fairly simple concepts: greetings, time and question. That way, the bot will be able to say hello to your user and gives the time when the user asks.

Go to time_chatbot/res and replace the content of the file "dictionary.json" with the following:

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