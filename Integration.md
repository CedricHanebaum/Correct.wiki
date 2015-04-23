# Integration

Integrating this plugin into your own eclipse enviroment is actually quite easy.
First you have to install the eclipse pde plugin via the eclipse marketplace.

Next you have to download clone the eclipse project from github into your eclipe workspace. After that, create a plugin project with exactly the same name as the folder you just cloned into your workspace.

On the next page, make sure to deselect the 'Generate an activator' option and click finish.

Thats it! Yout should be able to start a new eclipse instance with the plugin from within your eclipse now.

However, if you want to install the project into your current eclipse, navigate to File > Export. Select Plug-in Development > Deployable plug-ins and fragments. Select the 'Install into host Repository' option and finish.