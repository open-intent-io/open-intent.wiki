In this tutorial, we'll go through the entire process to plug your bot to Messenger.

Once your bot is ready, you must ensure that your docker container publish the port you put in the configuration files.

# Make your bot accessible by Facebook

To do make your bot accessible by Facebook, open the configuration file yourchatbot/config/general.json. You see that the port that Facebook will try to use is 5000. You thus need to map this port to any port of your host with docker. We can bind it to the same port on the host with the following command line:

