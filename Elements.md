# Elements
An element is a renderable object used in `CustomForm`.

The following elements are available:

## `Dropdown`
This element allows the player to select one of the given options.

Here is a simple example of how that would look as a code snippet:
```php
new Dropdown(
    // The text to display next to the dropdown
    text: "Example dropdown",
    // The options to display in the dropdown
    options: ["First", "Second"],
    default: 1, // The index in the `options` (e.g. "Second")
    // The callback function called with the value when the player submits the form
    callable: function(string $value): void {
        // $value is the selected option (in this case, "First" or "Second") 
        var_dump("Dropdown value: $value");
    }
),
```

## `Input`
This element allows the player to enter a string value.

Here is a simple example of how that would look as a code snippet:
```php
new Input(
    // The text to display next to the input
    text: "Sample input",
    // The value to display in the input field when the field is empty
    placeholder: "Placeholder text",
    // The value to display by default when the player opens the form
    default: "Default value",
    // The callback function called with the value when the player submits the form
    callable: function(string $value): void { var_dump("Input value: $value"); }
),
```

## `Label`
This element displays text in the form. This element can not be modified by the player.

Here is a simple example of how that would look as a code snippet:
```php
new Label(
    // The text to display
    text: "Example label"
);
```

## `Slider`
This element allows the player to select a value between a minimum and maximum value with an option of how much it should increase between each step.

Here is a simple example of how that would look as a code snippet:
```php
new Slider(
    // The text to display next to the slider
    text: "Example slider",
    // The minimum value of the slider
    min: 0,
    // The maximum value of the slider
    max: 10,
    // The amount of steps between the minimum and maximum value
    step: 1,
    // The default value of the slider
    default: 5,
    // The callback function called with the value when the player submits the form
    callable: function(int $value): void { var_dump("Slider value: $value"); }
),
```

## `StepSlider`
This element follows similar principles to `Dropdown` of selecting an option, however, it resembles the look of a `Slider`.

Here is a simple example of how that would look as a code snippet:
```php
new StepSlider(
    text: "Example step slider",
    steps: ["First", "Second", "Third"],
    default: 0, // "First"
    callable: function(string $value): void { var_dump("Step slider value: $value"); }
),
```

## `Toggle`
This element allows the player to select a value of either on or off (represented by a boolean in the library).

Here is a simple example of how that would look as a code snippet:
```php
new Toggle(
    text: "Example toggle",
    default: true,
    callable: function(bool $value): void { var_dump("Toggle value: " . var_export($value, true)); }
),
```