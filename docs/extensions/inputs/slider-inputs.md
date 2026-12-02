# Slider Inputs


Slider inputs are numeric inputs that let users choose a value by typing or by dragging a slider. Use `Scratch.ArgumentType.SLIDER` and configure the range on the argument itself.

```js extension=slider-inputs
class SliderInputs {
  getInfo() {
    return {
      id: "sliderinputsexample",
      name: "Slider Inputs",
      blocks: [
        {
          opcode: "amount",
          blockType: Scratch.BlockType.REPORTER,
          text: "amount [AMOUNT]",
          arguments: {
            AMOUNT: {
              type: Scratch.ArgumentType.SLIDER,
              defaultValue: 50,
              min: 0,
              max: 100,
              precision: 1
            }
          }
        },
        {
          opcode: "fineAmount",
          blockType: Scratch.BlockType.REPORTER,
          text: "fine amount [AMOUNT]",
          arguments: {
            AMOUNT: {
              type: Scratch.ArgumentType.SLIDER,
              defaultValue: 0,
              min: -1,
              max: 1,
              precision: 0.01
            }
          }
        }
      ]
    };
  }

  amount(args) {
    return args.AMOUNT;
  }

  fineAmount(args) {
    return args.AMOUNT;
  }
}

Scratch.extensions.register(new SliderInputs());
```

```js
AMOUNT: {
  type: Scratch.ArgumentType.SLIDER,
  defaultValue: 50,
  min: 0,
  max: 100,
  precision: 1
}
```

| Property | Description | Default |
| --- | --- | --- |
| `defaultValue` | The slider's initial value. | `0` |
| `min` | The lowest selectable value. | `0` |
| `max` | The highest selectable value. | `100` |
| `precision` | The step between selectable values. Decimals are supported. | `1` |

Each slider argument has its own settings. For example, one block can use a range of `0` to `100`, while another uses `-1` to `1` with a precision of `0.01`.

Slider inputs remain normal rounded numeric inputs, so users can replace them with reporter blocks or type a value precisely.
