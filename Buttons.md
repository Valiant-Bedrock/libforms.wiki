# Buttons
A button is a clickable element that can be used in a `SimpleForm` or `ModalForm`. It consists of a text and a callback function called `onClick`.
The callback function looks like this: `function(Player $player): void {}`.

## Basic Button
A simple button looks like this:
```php
new Button(
    text: "Example button",
    onClick: function(Player $sender): void { $sender->sendMessage("Secondary button clicked! "); }
)
```

## Image Button
Image buttons are more intricate in that they require an image type & source be provided:

### `ImageType`
This is an enum that has two options:
- `ImageType::PATH()` - This looks into the client's resource packs and attempts to locate a file by the passed path.
- `ImageType::URL()`- This is an absolute URL that can reference any image file (e.g. https://example.com/example.png)

### Example
A simple example of an image button may resemble something like so:
```php
new ImageButton(
    text: "Simple image button",
    type: ImageType::URL(),
    source: "https://example.com/example.png",
    onClick: function(Player $player): void { $player->sendMessage("click!"); }
)
```