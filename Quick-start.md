# Before we start

Before we start together, you will need some information to quickly build your first bot on your own.

## Model

A chatbot is a robot that interacts with your user. To do that, it needs to know how to do it. The model describes the expected interactions the bot will have with the user. Let say you are creating a bot that tells you what time it is. He needs to know what "time" means, right? And when he knows what time is, he needs to handle a conversation around "time". Those two parts are described in what we call the dictionary and the OIML (standing for Open-Intent Markup Language).
What is great about entity-based intent recognition is that you don't need to know anything about the syntax of the sentence. This is thus pretty easy for a computer to find those entities and, eventually, the user intent.

## Dictionary

The dictionary is the set of concepts and words (entities) that the bot "understands". For instance, if your bot is trying to sell a car to a customer, the dictionary may contain the following concepts: car, price, sale, speed. For each of them, there is a lexical field and particularly some words representing the same concept. The "car" entity could be associated to Ferrari, motor vehicle, bus, truck. Each of them having their own aliases. For instance "automobile" and "auto" are aliases of "car". You'll be able to describe and share those entities with others to build greater and greater bots. This is like robots learning the words of a dictionary.

## Intents

An intent is simply an ordered list of entities. For example, if the user asks "what time is it?", "what" may be a word associated to the entity "question" and "time" a word associated to the entity "time". The intent is ["question", "time"]. If the bot encounter this pattern in a user intent, he may tell the current time.
Those intents are described with human readable sentences in a script with the Open-Intent Markup Language format.

## The OIML

To ease the development of the chatbot we have created a simple language to help you teach your bot what interaction he may have with your user, what intents he may encounter and what are the actions he takes and the answers. Think of your bot as a child to whom you should learn what to say in a certain case or another. 
For example, if your bot asks: "do you want some water?", your user has 2 choices, "yes" or "no" (which may be entities, BTW). You should then tell to your bot what he should do in both cases: fill in a glass of water in a case and say goodbye in the other case.

