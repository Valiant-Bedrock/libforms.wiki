# Custom Elements

## Disclaimer
You should *not* have to extend the base `Element` class to achieve custom elements. Every client-supported element is implemented and can be found [here](https://github.com/Valiant-Bedrock/libforms/wiki/Elements).

## Creation
In this example, we will be creating a multiplied slider.

First, create a custom element class and extend it with an existing element:
```php
class MultipliedSlider extends \libforms\elements\Slider {}
```

Now that you have the base class, override the method `processData` like so:
```php
class MultipliedSlider extends \libforms\elements\Slider {

    public function processData(mixed $data): int|float {
        // TODO: logic!
    }
}
````

For our use case, we will create a constant `MULTIPLIER_AMOUNT`, process the slider data using the parent, and return a multiplied value of `$data` * `MULTIPLIER_AMOUNT`.

```php
class MultipliedSlider extends \libforms\elements\Slider {
    public const MULTIPLIER_AMOUNT = 5;

    public function processData(mixed $data): int|float {
        // process through original step slider first
        /** @var int|float $data */
        $data = parent::processData($data);
        return $data * self::MULTIPLIER_AMOUNT;
    }
}
````

## Usage
Now that we have the element, let's use it in a form!

```php
$form = new CustomForm(
    title: "Our new form!",
    elements: [
        new MultipliedSlider(
            text: "Example slider",
            min: 0,
            max: 10,
            step: 1,
            default: 5,
            callable: function(int $value): void {
                // if 5 is passed in, `$value` will be 25!
                var_dump("Slider value: $value");
            }
        )
    ]
);
assert($player instanceof Player);
$form->send($player);