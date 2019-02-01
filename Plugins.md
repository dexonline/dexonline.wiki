Plugins are classes that may modify parts of a normal page's logic. Examples currently in the code are

* `phplib/plugins/Spoof.php`: modifies the results page for a specific query _X_, showing the results for another query _Y_, but making it look like _X_ was searched for.
* `phplib/plugins/CallToAction.php`: call to action for occasional activism. Shown as a banner at the top of the page. Includes some cookie logic to allow users to dismiss the banner permanently.
* `phplib/plugins/Typewriter.php`: old April Fools' prank that makes search results appear slowly as if from a typewriter.

To write a new plugin, follow the steps below.

### Enable the plugin

Plugins are declared in `phplib/Config.php` in the `PLUGINS` constant. This is an array mapping the class name to its additional options, for example:

```php
const PLUGINS = [
  'CallToAction' => [
    'template' => '2017-02-01.tpl'
  ],
  'Spoof' => [
    'normalize' => true,
    'words' => [
      'rege' => 'regină',
    ],
  ],
  'Typewriter' => [],
];

```

Each plugin may have its own config variables. Please put them in the same section, `[plugins]`.

### Write the plugin class

Add a class under `phplib/plugins/`, extending `phplib/Plugin.php`. Override `Plugin` methods for which you wish to take any actions (by default they do nothing). Examples are:

* `htmlHead()`: whatever you print here will be printed in the HTML, at the end of the `<head>` tag;
* `cssJsSmarty()`: use this function to include CSS and JS files and to set Smarty variables;
* `searchInflected()`: this function is notified that a normal ("inflected form") search is complete and the definition list is available for tweaking.

See the existing plugins for examples.

### Naming conventions

* plugin classes are named `phplib/plugins/CamelCase.php`;
* plugin templates go in `templates/plugins/camelCase/*.tpl`;
* plugin CSS goes in `wwwbase/css/plugins/camelCase/*.css`;
* plugin JS goes in `wwwbase/js/plugins/camelCase/*.js`;
* plugin fonts go in `wwwbase/fonts/plugins/camelCase/*.ttf`;

### Optionally extend the plugin class

Plugins are notified at various points during the code flow and invited to modify the HTML and/or the search results. If you need your plugin to modify things it doesn't currently have access to, then:

* Add a new method to `Plugin.php`. The method should have an empty body so that it does nothing by default and children don't have to bother extending it.
* From the point where you would like your plugin to make modifications, call the method using `Plugin::notify('methodName', $arg1, $arg2, ...)`.
* Implement the method in your plugin class.

### Brief rationale

Before this plugin mechanism existed, every occasional prank was intertwined in the normal page logic. For example, the Spoof plugin had 30 lines of code sprinkled throughout `search.php`. This made the actual search algorithm harder to follow.

Instead, we allow plugins to register themselves as listeners (by declaring them in `phplib/Config.php`). Then, at certain points in the PHP code and Smarty templates, we call certain methods and invite plugins to output their own code. For example, in the `<head>` tag we call each plugin's `htmlHead()` method, at which point they may choose to include fonts.

This is less than ideal, but plugins by nature may want to modify lots of things. It is better to have calls to listeners all over the place than to have actual plugin code there.
