Skype4J has a powerful message formatting API, which breaks the limits of what you can do in the Skype client.

### Some useful information before you continue with this page:
* The 'chat' variable refers to an instance of [Chat](https://github.com/samczsun/Skype4J/blob/master/src/main/java/com/samczsun/skype4j/chat/Chat.java)

### Sending a message
To send a message, you should use `Chat#sendMessage(yourMessage)`

### Formatting messages
The [formatting package](https://github.com/samczsun/Skype4J/tree/master/src/main/java/com/samczsun/skype4j/formatting) contains everything you need for formatting messages.

##### Plain text messages
````
Message message = Message.create();
Text text = Text.plain("your plain text");
message.with(text);
````

##### Rich text messages
`````
Message message = Message.create();
Text text = Text.rich();
text.plain("your rich text");
text.withColor(Color.RED).withBlink()
message.with(text);
`````

[Text](https://github.com/samczsun/Skype4J/blob/master/src/main/java/com/samczsun/skype4j/formatting/Text.java) is a builder, so multiple methods can be used in one line of code. This allows for easy formatting of rich text.

###### Rich text elements
````
withColor(Color) - this allows you to assign a color to the text.
withLink(String) - this applies a url link to the text.
withBold() - this makes the text bold.
withItalic() - this makes the text italic.
withBlink() - this appears to make the text flash from visible to invisible with a delay of around half a second.
withUnderline() - this adds an underline to the text.
withStrikethrough() - this adds a strike through the text.
````

##### HTML formatted messages
Using the rich text formatting API is highly recommended!
````
Message message = Message.fromHtml("<b>your html rich text</b>");
````
Flaws in using this formatting method:
* You cannot send any characters used by html without referring to the Unicode values. E.g. < and >
* It runs slower than the rich text formatting API because it has to parse HTML from a String (can I get a confirmation on this?).
* Combining multiple messages requires lots more code because Message#with takes Text as the input parameter.