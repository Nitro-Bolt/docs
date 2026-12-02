# Branches


Branches allow you to easily create C-shaped blocks like conditionals and loops. For example, a `forever {}` block or a `repeat (10) {}` block.

To use branches in your extension, you can use the `branchCount` property.

:::note
`branchCount` can only be used in blocks with their block type set to `LOOP` or `CONDITIONAL`.
`LOOP` is recommended for blocks meant to be loops, as an icon will be added to indicate that it's mean to be a loop.
:::

Here is an example:

```js extension=branches
class Branches {
  getInfo() {
    return {
      id: "branchesexample",
      name: "Branches",
      blocks: [
        {
          opcode: "branch",
          blockType: Scratch.BlockType.CONDITIONAL,
          text: ["hello", "neighbor"],
          branchCount: 1
        }
      ]
    };
  }

  branch(args, util) {
    // this runs the code inside of a branch
    util.startBranch(
      1, /* the number of the branch */
      false /* is it going to loop? */
    );
  }
}
Scratch.extensions.register(new Branches());
```

Putting code inside of this block will run it normally.