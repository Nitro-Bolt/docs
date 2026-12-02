# Dual Blocks


Dual blocks can be used as both command blocks and reporters. They behave like normal command blocks when placed in a script and change to their reporter shape when placed in an input.

Define a dual block with `blockType: Scratch.BlockType.COMMAND`, then set `dualType` to its reporter type:

```js
{
  opcode: "changeCounter",
  blockType: Scratch.BlockType.COMMAND,
  dualType: Scratch.BlockType.REPORTER,
  text: "change counter by [AMOUNT]"
}
```

The same function implements both forms. Its return value is used when the block is a reporter. When the block is in a script, it runs like any other command block.

## Reporter types

`dualType` supports these values:

| Value | Reporter shape and value |
| --- | --- |
| `Scratch.BlockType.REPORTER` | Round string or number reporter |
| `Scratch.BlockType.BOOLEAN` | Hexagonal Boolean reporter |
| `Scratch.BlockType.OBJECT` | Object reporter |
| `Scratch.BlockType.ARRAY` | Array reporter |

`dualType` is only valid when `blockType` is `Scratch.BlockType.COMMAND`.

## Example

This counter extension uses a dual block for an operation that is useful in both positions. As a command, `change counter by (1)` updates the counter and continues the script. As a reporter, it updates the counter and reports the new value, so it can be used directly in another block.

```js extension=dual-blocks
class Counter {
  constructor() {
    this.value = 0;
  }

  getInfo() {
    return {
      id: "dualblockexample",
      name: "Counter",
      blocks: [
        {
          opcode: "changeCounter",
          blockType: Scratch.BlockType.COMMAND,
          dualType: Scratch.BlockType.REPORTER,
          text: "change counter by [AMOUNT]",
          arguments: {
            AMOUNT: {
              type: Scratch.ArgumentType.NUMBER,
              defaultValue: 1
            }
          }
        },
        {
          opcode: "counterValue",
          blockType: Scratch.BlockType.REPORTER,
          text: "counter value"
        },
        {
          opcode: "resetCounter",
          blockType: Scratch.BlockType.COMMAND,
          text: "reset counter"
        }
      ]
    };
  }

  changeCounter(args) {
    this.value += Scratch.Cast.toNumber(args.AMOUNT);
    return this.value;
  }

  counterValue() {
    return this.value;
  }

  resetCounter() {
    this.value = 0;
  }
}

Scratch.extensions.register(new Counter());
```
