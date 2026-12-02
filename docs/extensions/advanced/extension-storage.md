# Extension Storage


`extensionStorage` is a per-project and per-extension JSON storage area. Extensions can use it to persist small amounts of configuration or state that survive project save or load.

```js extension=extension-storage
(function(Scratch) {
  'use strict';

  if (!Scratch.extensions.unsandboxed) {
    throw new Error('This Extension Storage example must run unsandboxed');
  }

  class ExtensionStorage {
    constructor() {
      this.extensionId = 'extensionstorageexample';
    }

    getInfo() {
      return {
        id: this.extensionId,
        name: 'Extension Storage',
        blocks: [
          {
            opcode: 'save',
            blockType: Scratch.BlockType.COMMAND,
            text: 'save [DATA]',
            arguments: {
              DATA: {
                type: Scratch.ArgumentType.STRING,
                defaultValue: 'hello'
              }
            }
          },
          {
            opcode: 'load',
            blockType: Scratch.BlockType.REPORTER,
            text: 'load saved data'
          },
          {
            opcode: 'clear',
            blockType: Scratch.BlockType.COMMAND,
            text: 'clear saved data'
          }
        ]
      };
    }

    save(args) {
      const storage = Scratch.vm.runtime.extensionStorage;
      storage[this.extensionId] = {
        data: String(args.DATA)
      };
    }

    load() {
      const storage = Scratch.vm.runtime.extensionStorage;
      const entry = storage[this.extensionId];
      return entry ? entry.data : '';
    }

    clear() {
      delete Scratch.vm.runtime.extensionStorage[this.extensionId];
    }
  }

  Scratch.extensions.register(new ExtensionStorage());
})(Scratch);
```

## Access

The storage lives in two places:

| Location                          | Scope      | Description                                                      |
| --------------------------------- | ---------- | ---------------------------------------------------------------- |
| `runtime.extensionStorage`        | Global     | A shared object persisted in the project, keyed by extension ID. |
| `runtime.target.extensionStorage` | Per-target | A per-sprite/stage object, keyed by extension ID.                |

Both are plain JavaScript objects. Store your extension's data under your extension ID:

```js
const storage = Scratch.vm.runtime.extensionStorage;
storage["myextensionid"] = {
  data: "hello"
};
```

And read it back:

```js
const entry = Scratch.vm.runtime.extensionStorage["myextensionid"];
return entry ? entry.data : "";
```

## Persistence

`extensionStorage` is serialized into the project file and restored when the project loads.

- Global storage (`runtime.extensionStorage`) is saved in the project's top-level `extensionStorage` field.
- Per-target storage (`target.extensionStorage`) is saved in each target's `extensionStorage` field.

Only JSON-serializable values survive. Values are filtered to the extensions actually used by the project.

### Clearing

To remove your extension's data, delete the key:

```js
delete Scratch.vm.runtime.extensionStorage["myextensionid"];
```
