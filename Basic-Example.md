# Basic Example

```php
assert($player instanceof \pocketmine\player\Player);

// Create form
$form = new \libforms\CustomForm(
    title: "Example Form!",
    elements: [
        new \libforms\elements\Label(
            text: "Below are two example elements to use!"
        ),
        new \libforms\elements\Input(
            text: "Random text",
            placeholder: "Input text here",
            default: "random text", // TODO: Random text!
            callable: function (string $value): void {
                echo "Received input with value: $value" . PHP_EOL;
            }
        ),
        new \libforms\elements\Toggle(
            text: "Basic toggle",
            default: false,
            callable: function (bool $value) use($player): void {
                // NOTE: You shouldn't nest forms as it will lead to callback hell!
                $modal = new \libforms\ModalForm(
                    title: "Are you sure that you want the toggle to be " . var_export($value, true) . "?",
                    primaryButton: new \libforms\buttons\Button(
                        text: "Yes",
                        callable: function () use($value): void {
                            echo "Toggle is now " . var_export($value, true) . PHP_EOL;
                        }
                    ),
                    secondaryButton: new \libforms\buttons\Button(
                        text: "No",
                        callable: function () use($value): void {
                            echo "Oh, no! They declined!" . PHP_EOL;
                        }
                    )
                );
                // Send modal form to player
                $modal->send($player);
            }
        ),
    ]
);
// send form to player
$form->send($player);
```