# Extendables


Extendables are special arguments which can have a dynamic amount of inputs. For example, the `join () ()` block is extendable, which means you can join 2 or more stuff at a time, depending on what you need.

To use extendables in your extension, you can use the new `Scratch.ArgumentType.EXTENDABLE` argument type:

```js extension=simple-extendable
class SimpleExtendable {
  getInfo() {
    return {
      id: "simpleextendableexample",
      name: "Simple Extendable",
      blocks: [
        {
          opcode: "hello",
          blockType: Scratch.BlockType.REPORTER,
          text: "hello [INPUTS]",
          arguments: {
            INPUTS: {
              type: Scratch.ArgumentType.EXTENDABLE,
              text: "[ABC]",
              arguments: {
                ABC: {
                  type: Scratch.ArgumentType.STRING,
                  defaultValue: ""
                }
              }
            }
          }
        }
      ]
    };
  }

  hello(args, util) {
    // Returns an array with the values of all the ABC inputs, in order
    const values = util.extendableToArray(args, "INPUTS", "ABC");
    return values.join("");
  }
}
Scratch.extensions.register(new SimpleExtendable());
```

```scratch
(hello @addInput :: extension)
```
```scratch
(hello [ ] [ ] @delInput @addInput :: extension)
```

As you can see, there are some new things extendables implement:

- The `INPUTS` argument has its own text and arguments. The arguments inside the extendable argument represent what inputs appear as you extend or contract the block.
- We use the `util.extendableToArray(args, ...)` function to get the values of the inputs in the extendable.

## Nested Extendables

Since extendables allow normal arguments, they also allow extendables to be inside of them.

```scratch
nested layer 1 @addInput [10] | layer 1 layer 2 [5] || layer 2 [5] @delInput @addInput [10] @delInput @addInput :: extension
```

This is a nested extendable. Let's take a look at an example:

```js extension=nested-extendable
class NestedExtendable {
  getInfo() {
    return {
      id: "nestedextendableexample",
      name: "Nested Extendable",
      blocks: [
        {
          opcode: "nested",
          blockType: Scratch.BlockType.COMMAND,
          text: "nested [INPUTS]",
          arguments: {
            INPUTS: {
              type: Scratch.ArgumentType.EXTENDABLE,
              text: "layer 1 [HEY] [NUMBER]",
              arguments: {
                HEY: {
                  type: Scratch.ArgumentType.EXTENDABLE,
                  text: "layer 2 [ABC]",
                  arguments: {
                    ABC: {
                      type: Scratch.ArgumentType.NUMBER,
                      defaultValue: 5,
                    },
                  },
                  separator: "||",
                },
                NUMBER: {
                  type: Scratch.ArgumentType.NUMBER,
                  defaultValue: 10,
                },
              },
              separator: "|",
            },
          },
        },
      ],
    };
  }

  nested(args, util) {
    const numbers = util.extendableToArray(args, "INPUTS", "NUMBER");
    const abcValues = util.extendableToArray(args, "INPUTS", "HEY", "ABC");

    console.log("Numbers on layer one:", numbers);
    console.log("Numbers on layer two:", abcValues);

    abcValues.forEach((innerList, i) => {
      console.log(`Input ${i} has ${innerList.length} items in layer 2`);
    });
  }
}
Scratch.extensions.register(new NestedExtendable());
```

### Extendable to Array

The `util.extendableToArray(args, ...)` function automatically goes through different layers in nested blocks and gets their values. You can specify any amount of layers. For example:

- `util.extendableToArray(args, "INPUTS", "ABC")` -> Looks through the `INPUTS` argument (assuming it is an extendable) and gets the values of the `ABC` arguments.
- `util.extendableToArray(args, "LAYER1", "LAYER2", "NUM")` -> Same as the previous example, except it looks through `LAYER1`, then `LAYER2`, and finally gets the values of the `NUM` arguments.

:::note
`util.extendableToArray(args, ...)` can sometimes return an array with arrays on it (especially if it's two or more layers deep.)
:::

## Extendables Properties

These properties can be used inside of an argument with type extendable.

| Property        | Default     | Description                                                                         | Example |
| --------------- | -------- | ----------------------------------------------------------------------------------- | ------- |
| `defaultInputs` | `number` | Defines the default amount of inputs that should be on an extendable.               | `2`     |
| `minInputs`     | `number` | Defines the minimum amount of inputs that the extendable should be allowed to have. | `1`     |
| `maxInputs`     | `number` | Defines the maximum amount of inputs that the extendable should be allowed to have. | `10`    |
| `acceptArray`   | `boolean` | Allows an Array block to replace the extendable until it is removed.                | `false` |
| `separator`     | `string` | What the label between expendable inputs should have.                               | `", "`  |
