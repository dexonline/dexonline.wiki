Plugins are classes that may modify parts of a normal page's logic. Examples currently in the code are

* `phplib/plugins/Spoof.php`: modifies the results page for a specific query _X_, showing the results for another query _Y_, but making it look like _X_ was searched for.
* `phplib/plugins/CallToAction.php`: call to action for occasional activism. Shown as a banner at the top of the page. Includes some cookie logic to allow users to dismiss the banner permanently.
* `phplib/plugins/Typewriter.php`: old April Fools' prank that makes search results appear slowly as if from a typewriter.

To write a new plugin, follow the steps below.

## Enable the plugin

Plugins are declared in `dex.conf` in the `[plugins]` section:

```ini
[plugins]

; array of class names, each one residing in phplib/plugins and implementing a plugin
plugin[] = Spoof
plugin[] = CallToAction
plugin[] = Typewriter
```

Each plugin may have its own config variables. Please put them in the same section, `[plugins]`.

## Write the plugin class

Add a class under `phplib/plugins/`, extending `phplib/Plugin.php`. Override any existing `Plugin` methods (by default they change nothing). Examples are:

* `htmlHead()`: whatever you print here will be printed in the HTML, at the end of the `<head>` tag;
* `cssJsSmarty()`: use this function to include CSS and JS files and to set Smarty variables;
* `searchInflected()`: this function is notified that a normal ("inflected form") search is complete and the definition list is available for tweaking.

See the existing plugins for examples.

## Optionally extend the plugin class

Plugins are notified at various points during the code flow and invited to modify the HTML and/or the search results. If you need your plugin to modify things it doesn't currently have access to, then:

* Add a new method to `Plugin.php`. The method should have an empty body so that it does nothing by default and children don't have to bother extending it.
* From the point where you would like your plugin to make modifications, call the method using `Plugin::notify('methodName', $arg1, $arg2, ...)`.
* Implement the method in your plugin class.

## Brief rationale

