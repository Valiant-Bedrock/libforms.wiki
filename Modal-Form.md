# `ModalForm`
Similar to `SimpleForm`, this form contains a title, two buttons (a primary and secondary) and a string of text.
One major difference between the two is that the `ModalForm` is laid out in a way that presents the
string of text as the main content of the form. This is useful for forms that want to ensure a user's selection (Yes/No, Submit/Cancel, etc.)


To read more about buttons, please visit [this link](https://github.com/Valiant-Bedrock/libforms/wiki/Buttons).

If you'd rather just see an example of how modal forms are used with images, please continue below.


## Example
Here is a small example of how this could be implemented and its result:

### Code snippet
```php
new ModalForm(
    title: "Modal Form",
    content: "This is a modal form's content.",
    primaryButton: new Button(
        text: "Primary button",
        onClick: function(Player $player): void { $player->sendMessage("Primary button clicked!"); }
    ),
    secondaryButton: new Button(
        text: "Secondary button",
        onClick: function(Player $player): void { $player->sendMessage("Secondary button clicked!"); }
    ),
    onClose: function(Player $player): void { $player->sendMessage("Modal form was closed!"); }
),
```

### Result
<img src="https://github.com/Valiant-Bedrock/libforms/raw/master/.github/images/modal_form.png" alt="Modal Form Rendered" width="450"/>

### Output (If the player clicks the secondary button)
<img src="https://github.com/Valiant-Bedrock/libforms/raw/master/.github/images/modal_form_output.png" alt="Modal Form Output" width="450"/>
