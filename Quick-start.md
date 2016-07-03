# Food bot

Let's start with a very simple use case. We want our bot to ask you what you want to eat tonight and order something for you.

Here is the script you would write to handle the given use case. We will go into more details below.

    {
    @root
        -Hello
            #greetings
        -Would you want to eat a pizza, a hamburger or a salad?
    @get_food_type
        -Pizza, please.
            #get_food_type
            * I did not understand. Pizza, hamburger or salad?
        -Got it, you want _, right?
    @yesno
        -Yes!
            #confirm
        -I'm ordering, it is gonna be _$.
    @end
    }

    {
    @yesno
        -No
            #notunderstood
        -Tell me what you want.
    @get_food_type
    }


The dictionary of entities is the following:
    
    {
        "entities": {
            "greetings": {
                "hello": ["hi", "yep", "yo", "hey"]
            },
            "food_type": {
                "pizza": [],
                "hamburger": ["big mac", "cheeseburger", "burger"],
                "salad": []
            },
            "yes_no": {
                "yes": [],
                "no": []
            }
        }
    }

And the Javascript snippet to handle the order:

    module.exports = {
        "#get_food_type": function(intentVariables, sessionId, next) {
            var replyVariables['0'] = intentVariables['food_type0'];
          	food_type = intentVariables['food_type0'];
            next(replyVariables);
        },
        "#confirm": function(intentVariables, sessionId, next) {
            if(food_type == 'pizza') {
                replyVariables['0'] = '8';
            }
            replyVariables['0'] = '5';
            next(replyVariables);
        }
    }