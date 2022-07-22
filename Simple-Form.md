# `SimpleForm`

This form consists of a title, a string of text (also known as `content`), and a list of buttons.

To know more about buttons, please visit [this link](https://github.com/Valiant-Bedrock/libforms/wiki/Buttons).

If you'd rather just see an example and associated images, continue below.


## Example
Here is a small example of how this could be implemented and its result:

### Code snippet:

```php
new SimpleForm(
    title: "Simple Form",
    content: "This is a simple form's content.",
    buttons: [
        new Button(
            text: "Button 1",
            onClick: function(Player $player): void { $player->sendMessage("First button clicked! "); }
        ),
        new Button(
            text: "Button 2",
            onClick: function(Player $player): void { $player->sendMessage("Second button clicked! "); }
        ),
    ],
    // This is called when the form is closed.
    onClose: function(Player $player): void { $player->sendMessage("Simple form was closed!"); }
)
```
### Result

<img src="https://github.com/Valiant-Bedrock/libforms/raw/master/.github/images/simple_form.png" alt="Simple Form Rendered" width="450"/>


### Output (If the player clicks the first button)
<img src="https://github.com/Valiant-Bedrock/libforms/raw/master/.github/images/simple_form_output.png" alt="Simple Form Output" width="450"/>