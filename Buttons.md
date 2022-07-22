# Buttons
A button is a clickable element that can be used in a `SimpleForm` or `ModalForm`. It consists of a text and a callback function called `onClick`.
The callback function looks like this: `function(Player $player): void {}`.


A simple button looks like this:
```php
new Button(
    text: "Example button",
    onClick: function(Player $sender): void { $sender->sendMessage("Secondary button clicked! "); }
)
```