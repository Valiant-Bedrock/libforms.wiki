# `CustomForm`
This form is composed of a title, a list of elements and a client-sided, hardcoded submit button.

To learn more about elements, please visit [this link](https://github.com/Valiant-Bedrock/libforms/wiki/Elements).

If you'd prefer a simple, hands-on example with images, please continue below.


## Example

Here is a small example of how this could be implemented and its result:

### Code snippet:

```php
// NOTE: $player is a `Player` object.

new CustomForm(
    title: "Custom Form",
    elements: [
        new Dropdown(
            text: "Sample dropdown",
            options: ["Option 1", "Option 2", "Option 3"],
            default: 0, // "Option 1"
            callable: function(string $value) use ($player): void { $player->sendMessage("Dropdown value: $value"); }
        ),
        new Input(
            text: "Sample input",
            placeholder: "Placeholder text",
            default: "Default value",
            callable: function(string $value) use ($player): void { $player->sendMessage("Input value: $value"); }
        ),
        new Label(text: "Sample label"),
        new Slider(
            text: "Sample slider",
            minimum: 0,
            maximum: 100,
            step: 1,
            default: 50,
            callable: function(int|float $value) use ($player): void { $player->sendMessage("Slider value: $value"); }
        ),
        new StepSlider(
            text: "Sample step slider",
            steps: ["Step 1", "Step 2", "Step 3"],
            default: 2, // "Step 3"
            callable: function(string $value) use ($player): void { $player->sendMessage("Step slider value: $value"); }
        ),
        new Toggle(
            text: "Sample toggle",
            default: true,
            callable: function(bool $value) use ($player): void { $player->sendMessage("Toggle value: " . var_export($value, true)); }
        )
    ]
)
```

### Result
<img src="https://github.com/Valiant-Bedrock/libforms/raw/master/.github/images/custom_form_1.png" alt="Custom Form Rendered (1)" width="450"/>
<img src="https://github.com/Valiant-Bedrock/libforms/raw/master/.github/images/custom_form_2.png" alt="Custom Form Rendered (1)" width="450"/>

### Output (With modified data)
<img src="https://github.com/Valiant-Bedrock/libforms/raw/master/.github/images/custom_form_output.png" alt="Custom Form Output" width="450"/>
