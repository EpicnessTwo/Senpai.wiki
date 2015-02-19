Bellow is instructions on how to add more plugins to the bot!

For a start, navigate to the Phergie\Plugin folder and make a new ".php" file.
Then for a start add this:

    <?php
    class Phergie_Plugin_(Your Plugin Name) extends Phergie_Plugin_Abstract
    {

Next, you're going to want to add plugins that this one can call by making a function called onLoad()

    public function onLoad()
    {
        $this->getPluginHandler()->getPlugin('Command');
        $this->getPluginHandler()->getPlugin('Send');
        $this->getPluginHandler()->getPlugin('Permission');
    }

Using that above, you are loading the plugins "Command", "Send", and "Permission".

Now, you are going to want to create something here! E.G. a command!

    public function onCommandSomething()
    {
        $event = $this->getEvent();
	$source = $event->getSource();
	$nick = $event->getNick();
	$hostmask = explode("!", $this->event->getHostmask());
	$hostmask = $hostmask[1];        

        $this->plugin->send->send($source, "Hello, World!", $nick);
    }

There you go! You have a command!

To be continued!