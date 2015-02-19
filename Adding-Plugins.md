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



To be continued!