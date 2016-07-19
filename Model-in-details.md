A chatbot is a robot that interacts with your user. For that, he needs to know how to do it. The **model** describes the expected interactions the bot may have with your users. 

Let say you are creating a bot that tells you what time it is. He needs to know what "time" means, right? And when he knows what time is, he also needs to handle a conversation around "time". Those two parts are described in what we call a dictionary and a OIML (standing for Open-Intent Markup Language) script.

What is great about entity-based intent recognition is that you don't need to know anything about the syntax of the sentence. This is a complicated problem for computers due to the ambiguity of the language. However, this is pretty easy for a computer to find entities and, eventually, the user intent based on those entities.

# Dictionary

The dictionary is a set of concepts and words (entities) that the bot "understands" and can detect in sentences. For instance, if your bot is trying to sell a car to a customer, the dictionary may contain the following concepts: "car", "price", "sale", "speed". For each of them, there is a lexical field and particularly some words representing the same concept. The "car" entity could be associated to "Ferrari", "motor vehicle", "bus", "truck". Each of them having their own aliases. For instance "automobile" and "auto" are aliases of "car". 

You'll be able to describe and share those entities with other developer to build greater and greater bots. This is like robots learning the words of a dictionary.

# Intents

An intent is simply an ordered list of entities. For example, if the user asks "what time is it?", "what" may be a word associated to the entity "question" and "time" a word associated to the entity "time". The intent is thus ["question", "time"]. As soon as the bot encounters this pattern in a sentence, he may tell your user the current time.

With open-intent, those intents are described with human readable sentences in a script using the Open-Intent Markup Language format.

# The OIML language

To ease the development of the chatbot we have created a simple language to help you teach your bot what interaction he may have with your user, what intents he may encounter and what are the actions to take and the answers to send.

Think of your bot as a child to who you teach what to say in a certain case or another. 
For example, if you tell your bot to ask: "do you want some water?", your user has 2 choices, "yes" or "no" (that might be entities, BTW). You should then tell to your bot what he should do in both cases: fill in a glass of water (via user defined commands) in a case and say goodbye in the other case.

# The user defined commands

At every stage of the conversation with the user, the bot may do some processing according to what the user says or requires. If the user asks: "what is the sum of two and three?", the bot must compute 2+3 and sends back the answer 5.
This can be done with the Javascript user defined commands. Those commands are JS functions called by the bot when he finds the corresponding intent. Those functions are in a Javascript object in which keys are the command IDs defined in the OIML script and values are Javascript functions.

If you want a concrete example of each part, have a look at the time bot tutorial available [here](https://github.com/open-intent-io/open-intent/wiki/Time-bot-tutorial).