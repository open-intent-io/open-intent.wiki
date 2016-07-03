# Food bot

Let's start with a very simple use case. We want our bot to ask you what you want to eat tonight and order something for you.

`{`
`@root`
    `-Hello`
        `#greetings`
    `-Would you want to eat a pizza, a hamburger or a salad?`
`@get_food_type`
    `-Pizza, please.`
        `#get_food_type`
        `* I did not understand. Pizza, hamburger or salad?`
    `-Got it, you want _`
`@end`
`}`
