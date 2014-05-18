### Installation
For this script you need Google Chrome with [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo), Firefox with [Greasemonkey](https://addons.mozilla.org/firefox/addon/greasemonkey/) or vintage Opera with [Violentmonkey](https://addons.opera.com/ru/extensions/details/violent-monkey/)

If your browser meet this requirements, then just [click this link](https://github.com/desudesutalk/desudesutalk/raw/master/ddt.user.js), and script will be automatically installed.

This script should work on 4chan without any other extensions or userscripts. It also should work with 4chanx extension.

Also, script can work on other imageboards what is based on KusabaX or Tinyboard. But in this case you also need [Dollchan Extension Tools](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools)

### Quick howto
1. Login (choose a pass and magic number)
2. Write reply, select image
3. Open quick reply / reply form
4. Fill in captcha
5. On DDT click crypt and reply
6. Collect others keys by clicking `[ADD]` on their messages


### How to use script (extended version)

After installing this script, open any thread (or refresh if you have one open). In the right bottom you will see this icon

![Icon](https://github.com/desudesutalk/desudesutalk/raw/gh-pages/img/icon.png)

Click on it and script *window* will pop up. Script has three tabs and at the beginning we need one named "Log In!"

![Log in](https://github.com/desudesutalk/desudesutalk/raw/gh-pages/img/login_empty.png)

To use this script, you need to choose a password and number (remember them and keep in secret). Enter password and number, click the button, and after some long and heavy math (browser may even get unresponsive), you will see your Identicon

![Identicon](https://github.com/desudesutalk/desudesutalk/raw/gh-pages/img/login_identicon.png)

Login process is really a generation of [RSA](http://ru.wikipedia.org/wiki/RSA) keys. Under identicon you will see hash of you **public** key. Actually this operation should be done only once. After this your keys will be stored in userscript plugin of your browser

Now switch back to "Messages" tab.

![Main UI](https://github.com/desudesutalk/desudesutalk/raw/gh-pages/img/interface_unknowns.png)

At the bottom you can see:
* "Write message" - obviously this will bring up post form. This will be described later. 
* "Get old messages" - if you click this, script will scan all already posted images for hidden messages.
* "autoscan" - this checkbox enables automatic scan of images loaded after thread update (without page refresh)
* "check for new" - just a little helper to check thread for new posts.

Ok, we are in thread, so press "Get old messages" button to scan already posted images. If any exists they will be displayed in script window (as on previous screenshot). In each message header you see poster name ("Unknown" - because we do not have their keys in our contacts list) and a button `[ADD]`. Press this button to add this keys to you contacts. Name them as you wish, later you will be able to rename them (or delete)

Now switch to "Contacts" tab

![Контакты](https://github.com/desudesutalk/desudesutalk/raw/gh-pages/img/contacts.png)

Here you can delete contact you don't need any more. You also can disable contacts. This is just as deleting, but you continue see this contact names (strike through). Useful if you want to remember someone you do not like. And last one: groups. Contacts can be in multiple groups, just separate them with semicolon `;`. When you write message you can select group of contacts who will be able read your message. 

And now about "who can read what" and what "**NOT FOR YOU! CAN'T BE DECODED!**" means. When you add someone as contact, you add his **public** key to your address book. When you send message it is encrypted with random AES key. And then this key is encrypted with RSA for each of your contacts (or for selected group only) except disabled ones.

Only contacts for whom AES key was encrypted and added to message will be able to read what you write.

Messages has `info` button. If you press it, you will see who can read this message.

![Message info](https://github.com/desudesutalk/desudesutalk/raw/gh-pages/img/info_header.png)

Note: `[get clean image]` - by clicking this you will download image **without** embedded message. Just for case when you want to save image, but doesn't want to save secret message in it.

Now, after you log in and get some contacts it is time to write something so others will be able to add you (and thus make you able to read what they write)

![Posting form](https://github.com/desudesutalk/desudesutalk/raw/gh-pages/img/post_form.png)

From top to bottom and from left to right: 

We see our Identicon (just to be sure what we use correct login). 

Next control selects who will be able to read your message. It can be all your contacts or specific group (note: excluding disabled contacts) or you can send directly to one of your contacts (including disabled!). Direct messages can be read only by you and contact you select. You can also press `direct` button on message to write selected person directly.

File selector. Click it and select image you want to use as message container. After image selection you can hover mouse over this field and see image preview in popup. Useful to check what you actually selected.

Then you see several buttons for message formatting. This is plain simple - select part of your text you want to make **bold**, *italic*, strike, `code like` or be in spoiler or ironic (yes, someone can't into irony if you not mark it properly) and press one of this button. With `>` button you can insert citation of text selected in others messages.

Text area is for message. Really.

And last ones are "crypt and send" button and "message preview" link. First one will send your message to thread. And if you hover cursor over the link, you will see in popup how your formatting looks like.

One thing you also should know: if you need to enter captcha or if you want to add some regular text to your post, you should enter all this in quick reply form of 4chan. And after that press "crypt and send" - your regular post will be sent with encrypted image.

**What all, folks!**



