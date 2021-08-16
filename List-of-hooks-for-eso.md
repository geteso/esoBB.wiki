There are plenty of hooks throughout this forum software's code which you can hook into with your own plugins.  The intention behind hooks is to provide a framework for developers wishing to add onto their forum, which is known as *extensibility.*  If you're looking to create a plugin but can't find the hook that you need, don't hesitate to start a new conversation about it.

#### "Hooking" your code
```php
$controller→addHook(“hookName”, “yourFunction”);
```
Here is an example from the _Debug_ plugin in which two functions are "hooked" into the `beforeDatabaseQuery` and `afterDatabaseQuery` hooks:
```php
function init()
{
	parent::init();
	
	// Add hooks to be run before and after database queries.
	$this->eso->addHook("beforeDatabaseQuery", array($this, "startQueryTimer"));
	$this->eso->addHook("afterDatabaseQuery", array($this, "addQuery"));

	// Add a hook to the bottom of the page, where we'll output the debug information!
	$this->eso->addHook("pageEnd", array($this, "renderDebug"));
}
```

### "eso" controller
```php
beforeDatabaseQuery(&$this, &$query); // Before a database query is executed.
afterDatabaseQuery(&$this, $query, &$result); // After a database query is successfully executed.
init(&$this); // eso controller initialization.
beforeLogin(&$this, &$components); // Before the login query is constructed and executed.
logout(&$this); // When the user logs out.
getStatistics(&$this, &$result); // When forum statistics are fetched.
ajax(&$this, &$return); // When an AJAX request to the controller is made.
star(&$this, $conversationId); // When a conversation is starred or unstarred.
changeMemberGroup(&$this, &$group); // Changing a member's group.
finishAjax(&$result); // Before the $result array is outputted as a JSON string.
```

This page will be continued!