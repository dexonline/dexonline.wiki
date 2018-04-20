Plugins are classes that may modify parts of a normal page's logic. Examples currently in the code are

* `phplib/plugins/Spoof.php`: modifies the results page for a specific query _X_, showing the results for another query _Y_, but making it look like _X_ was searched for.
* `phplib/plugins/CallToAction.php`: call to action for occasional activism. Shown as a banner at the top of the page. Includes some cookie logic to allow users to dismiss the banner permanently.
* `phplib/plugins/Typewriter.php`: old April Fools' prank that makes search results appear slowly as if from a typewriter.

To write a new plugin, follow the steps below.
