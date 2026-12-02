# Objects & Arrays


NitroBolt lets extensions work with pure JavaScript objects and arrays. There are two sides to this:

- **Argument types** (`Scratch.ArgumentType.OBJECT`, `Scratch.ArgumentType.ARRAY`) which make an input slot only accept object/array-shaped reporters.
- **Block types** (`Scratch.BlockType.OBJECT`, `Scratch.BlockType.ARRAY`) which let a block return a pure object or array, with a distinct block shape so users can tell them apart.

Here's a full example:

```js extension=object-array
class ObjectArray {
  getInfo() {
    return {
      id: "objectarrayexample",
      name: "Object & Array",
      blocks: [
        {
          opcode: "object",
          blockType: Scratch.BlockType.OBJECT,
          text: "object with [KEY] = [VALUE]",
          arguments: {
            KEY: {
              type: Scratch.ArgumentType.STRING,
              defaultValue: "key"
            },
            VALUE: {
              type: Scratch.ArgumentType.STRING,
              defaultValue: "value"
            }
          }
        },
        {
          opcode: "array",
          blockType: Scratch.BlockType.ARRAY,
          text: "array with [ITEM]",
          arguments: {
            ITEM: {
              type: Scratch.ArgumentType.STRING,
              defaultValue: "item"
            }
          }
        },
        {
          opcode: "readKey",
          blockType: Scratch.BlockType.REPORTER,
          text: "key [KEY] of [OBJ]",
          arguments: {
            KEY: {
              type: Scratch.ArgumentType.STRING,
              defaultValue: "key"
            },
            OBJ: {
              type: Scratch.ArgumentType.OBJECT
            }
          }
        },
        {
          opcode: "length",
          blockType: Scratch.BlockType.REPORTER,
          text: "length of [ARR]",
          arguments: {
            ARR: {
              type: Scratch.ArgumentType.ARRAY
            }
          }
        }
      ]
    };
  }

  object(args) {
    return { [args.KEY]: args.VALUE };
  }

  array(args) {
    return [args.ITEM];
  }

  readKey(args) {
    if (!args.OBJ) return "";
    return args.OBJ[args.KEY];
  }

  length(args) {
    if (!args.ARR) return 0;
    return args.ARR.length;
  }
}
Scratch.extensions.register(new ObjectArray());
```
