In this tutorial, we'll go through the entire process to plug your bot to Messenger.

<p align="center">
  <img src="https://github.com/open-intent-io/open-intent/blob/boost-static/doc/img/facebook.png" alt="Facebook"/>
</p>

# Make your host accessible by Facebook

To do make your bot accessible by Facebook, open the configuration file yourchatbot/config/general.json. You see that the port that Facebook will try to use is 5000. You thus need to map this port to any port of your host with docker. You can bind it to the same port on the host with the following command line:

    docker run -v $(pwd)/yourchatbot:/app -p 5000:5000 -it openintent/chatbot

Now, you chatbot is accessible on your host on port 5000. 

Unfortunately, this will not be sufficient for Facebook to contact your bot in most cases because you are probably behind a firewall either on your machine or somewhere in your network.

_**ngrok** is a simple tunnel solution to bypass the firewall but you must be careful while using it. We advise you to use the free version for testing only and for a small period of time. Indeed, with this tunnel your computer will be accessible by anyone who has access to the randomly generated URL you'll get from the *ngrok* service._

To deploy **ngrok** you can download the binary from the [website](https://ngrok.com/download) and install it manually or use "npm install -g ngrok" that will install the binary for you. Once done, type 
    
    ngrok http 5000

and you'll see the following screen that informs you that your port 5000 on localhost is accessible via https://cd33c0c4.ngrok.io from the outside world.

<p align="center">
  <img src="https://github.com/open-intent-io/open-intent/blob/boost-static/doc/img/ngrok.png" alt="Ngrok"/>
</p>



# Prepare your Facebook App to redirect messages to your chatbot.

Facebook requires you create a Facebook page that will be the identity of your bot. You can do it from your Facebook account.

<p align="center">
  <img src="https://github.com/open-intent-io/open-intent/blob/boost-static/doc/img/create_fb_page.png" alt="Create Facebook page"/>
</p>

Then go to the Facebook developer page at https://developers.facebook.com to create a new Facebook App.

<p align="center">
  <img src="https://github.com/open-intent-io/open-intent/blob/boost-static/doc/img/create_fb_app.png" alt="Create Facebook app"/>
</p>

When you are done you have everything you need to set everything up with your bot.



# Subcribe to a webhook from Facebook.

To plug your bot you need to subscribe to a webhook so that your user messages goes to the bot via your **ngrok** tunnel.

<p align="center">
  <img src="https://github.com/open-intent-io/open-intent/blob/boost-static/doc/img/fb_menu.png" alt="Facebook menu"/>
</p>

Add a subscription to a page and configure the webhook with your **ngrok** URL to which you append **/messenger/chat** as in the example. While subscribing, Facebook asks you to set a token. You can type anything you want as long as you remember it because you'll need it in few minutes.

<p align="center">
  <img src="https://github.com/open-intent-io/open-intent/blob/boost-static/doc/img/subscribe_webhook.png" alt="Subscribe to webhook"/>
</p>

# Connect the open-intent bot to your Facebook App

Once everything is ok, open **mychatbot/config/messenger/default.json**. There are 3 entries you need to fill in with tokens from Facebook.

MESSENGER_VALIDATION_TOKEN is the token you set during the subscription.

MESSENGER_APP_SECRET is in the dashboard page. You must unhide the field to see it.

<p align="center">
  <img src="https://github.com/open-intent-io/open-intent/blob/boost-static/doc/img/fb_app.png" alt="Facebook App dashboard"/>
</p>

And MESSENGER_PAGE_ACCESS_TOKEN is in the Messenger page accessible from the **Messenger** menu.

<p align="center">
  <img src="https://github.com/open-intent-io/open-intent/blob/boost-static/doc/img/page_access_token.png" alt="Facebook page access token"/>
</p>

The tokens are now saved in the config and the subscription on Facebook side is enabled as shown in the screenshot above. You're bot is now configured to work on Messenger. You can easily talk to it from the Facebook page to test.
