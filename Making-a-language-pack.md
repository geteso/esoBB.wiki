Making a language pack is pretty easy. Having some basic PHP or HTML knowledge can help, but is by no means necessary.

### Creating a new language file
In your forum directory on your server, there is a folder called `languages`. This folder contains a couple of `.php` files, each of which is an entire language pack.

To create a custom language pack, make a copy of `English (casual).php` and rename it to whatever you want. You might call it `Spanish.php` or `l33t.php`. (Make sure you leave the extension as `.php` or it won't work!)

Open this file in a text editor. It might look a little complex at first, but stick with it! Every piece of text in the entire forum is listed in this file.

> **Note:** If you just want to edit a couple of lines rather than create an entire new language pack, just add your customized language definitions to `config/custom.php`. This way you won't need to worry about updating your language file every time you upgrade to a newer version of the software.

### Changing basic stuff
Let's say you want to change the "Join this forum" link in the menu bar. Search for "Join this forum" and you'll find a line that looks something like this:

```php
"Join this forum" => "Join this forum!",
```

The first part, `"Join this forum" =>`, is what we call the **key**. Don't change it! The part that you want to edit is after the `=>` symbol. So if I wanted to have this link say "Sign up!", I would type:

```php
"Join this forum" => "Sign up!",
```

Done! (Make sure you leave the comma at the end of the line or bad things will happen.)

### Advanced editing
Let's try editing one that is a bit trickier. When a user is added to a private conversation, they receive an email. How do we edit the text of this email?

First off, we find the corresponding language entry by searching for some text that we know is in the existing email - `"you have been added to a private conversation"`. We find this:

```php
"privateAdd" => array(
"subject" => "%s, you have been added to a private conversation",
"body" => "%s, you have been added to a private conversation titled '%s'.\n\nTo view this conversation, simply visit the following link:\n%s"),
```

As we can see, there are two entries: one for the email subject and one for the body. But what are the `%s` and `\n` characters?

  * `%s` is a placeholder which the software substitutes with something more meaningful. In this case, the body will end up as `"Username, you have been added to a private conversation titled 'Title of private conversation'..."`.
  * `\n` is called a newline and is the same as pressing **enter** or **return** on your keyboard. So to start a new paragraph we type `Paragraph 1\n\nParagraph 2`.

I might change it in the following way:

```php
"privateAdd" => array(
"subject" => "You have a new message, %s",
"body" => "Hey %s.\n\nThere's a new conversation called '%s', and you've been invited to participate in it! Check out this link: %s"),
```

### The weird programming stuff in some of the definitions
That's all there is to it... except for one more thing. A few of the messages in the language packs contain some programming jargon.

```php
"incorrectLogin" => array("class" => "warning", "message" => "Your login details were incorrect. <a href='" . makeLink("forgotPassword") . "'>Have you forgotten your password?</a>."),
```

What does it mean? Well, the `makeLink("forgotPassword")` thing is getting a bit technical, but with a bit of HTML knowledge you should be able to edit these messages - just change the text within the tags. If in doubt either ask for help at [geteso.org](https://geteso.org) or just work around it.

To change messages, ignore the `"class" => "warning"` section and just focus on the `"message" => "blah blah"` part.

```php
"incorrectLogin" => array("class" => "warning", "message" => "Wrong login, kid! <a href='" . makeLink("forgotPassword") . "'>Click here</a> if you forgot your password."),
```

### Contributing a language pack
If you're multilingual and you've made a translation language pack (or if you've just made a fun language pack!), you can always [start a conversation about what you've created](https://geteso.org/conversation/new/) so other people can use it. Just use the tag "language pack" or [send an e-mail to me](mailto:grntbg@gmail.com).

Credit to [Toby Zerner](http://tobyzerner.com) for writing most of this page.