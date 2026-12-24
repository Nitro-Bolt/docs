# Target JSON

A target is defined as either the stage or a sprite. In JSON, they are represented as objects with the following properties:
- `isStage` - Whether the target is the stage or not. There should be exactly one stage in a project.
- `name` - A human-readable name for the target. If `isStage` is `true`, this will always be `"Stage"`.
- `variables` - An object where the keys are variable IDs and the respective value of each is a [variable array](#variables). Variables in the stage target are available to all sprites.
- `lists` - Similar to `variables`, `lists` is an object where the keys are list IDs and the respective value of each is an array which makes up the list data. The first element is the list name and the second is an array containing all the list's values.
- `tables` - Also similar to the previous two, `tables` is an object where the keys are table IDs and the respective value of each is an array which makes up the table data. The first element is the table name and the second is an array of rows. The rows are an array of values.
- `broadcasts` - An object where the keys are the IDs of broadcasts and their respective values are the names of the broadcasts as a string.
- `blocks` - This is an object where the keys are block IDs and their values are [blocks](#blocks).
- `comments` - An object where the keys are the IDs of comments and their respective values are [comment objects](#comments).
- `groups` - An object where the keys are IDs of the groups and their values are [group objects](#groups).
- `currentCostume` - The index of the costume/backdrop currently being displayed.
- `costumes` - An array of [costume objects](#costumes).
- `sounds` - An array of [sound objects](#sounds).
- `assets` - An array of [asset objects](#assets).
- `volume` - The volume of the target, from 0-100.
- `layerOrder` - The Z-index of the target. The stage is at Z-index 0.

## Stage-only Properties

- `tempo` - The tempo of the target, in BPM. Used for the Music extension. The default value is `60`.
- `videoTransparency` - The transparency of the video, from 0-100. Used for the Video Sensing and Face Sensing extensions. The default value is `50`.
- `videoState` - Possible values are `"off"`, `"on"`, and `"on-flipped"`. Used for the Video Sensing and Face Sensing extensions. Note that video will only appear if the project has an extension that uses video input. The default value is `"on"`.
- `textToSpeechLanguage` - The language used for the Text-to-Speech extension. Either a locale string or `null`.

## Sprite-only Properties

- `folderId` - The ID of the folder this sprite belongs to. Not present if the sprite doesn't belong to a folder.
- `visible` - Whether the sprite is visible or not.
- `x` - The X position of the sprite from the center of the stage.
- `y` - The Y position of the sprite from the center of the stage.
- `size` - The size of the sprite, with `100` being the base value.
- `direction` - The direction the sprite is facing, with `90` being the base value.
- `draggable` - Whether the sprite is draggable or not.
- `rotationStyle` - Possible values are `"all around"`, `"left-right"`, and `"don't rotate"`.

## Variables
Variables are stored as arrays. The first element of a variable array is the variable name. The second element is the value, and the third, if present, is `true` if the variable is a [cloud variable](../cloud/variables.md).

```json example
{
  "variables": {
    "`jEk@4|i[#Fk?(8x)AV.-my variable": [
      "my variable",
      0
    ]
  }
}
```

If a variable has a [custom type](../extensions/custom-types.md), the second element should be an object. This object should have a `_customType` property which is the ID of the custom type. The `data` property of the object should have another `data` field providing data for the custom type and a `value` property giving a raw representation of the value. This means a format other NitroBolt blocks can parse.

```json example
{
  "variables": {
    "`jEk@4|i[#Fk?(8x)AV.-my variable": [
      "my variable",
      {
        "_customType": "ChessGame",
        "data": {
          "data": {
            "event": "World Chess Championship",
            "site": "Geneva, Switzerland",
            "date": "2026-12-10",
            "round": "13",
            "white": "Javokhir Sindarov",
            "black": "Gukesh Dommaraju",
            "result": "1/2-1/2",
            "whiteelo": "2782",
            "blackelo": "2710",
            "opening": "Sicilian Defense: Alapin Variation",
            "timecontrol": "40/7200:1800+30"
          },
          "value": "Javokhir Sindarov (2782) vs. Gukesh Dommaraju (2710), World Chess Championship, 1/2-1/2"
        }
      }
    ]
  }
}
```

## Blocks

### Object Format
Most blocks are represented as objects. Block objects have the following properties:
- `opcode` - The block type.
- `next` - The ID of the next block in a stack, or `null`.
- `parent`
  - If the block is a stack block and there is a previous block in the stack, this is the ID of the previous block.
  - If the block is the first stack block inside of a C block, this is the ID of the parenting C block.
  - If the block is used as a reporter inside another block, this is the ID of the block containing the reporter.
  - Otherwise, this is `null`.
- `inputs` - This is an object associating input names with arrays. These arrays represent inputs into which other blocks may be dropped, including C blocks. The first element of each array is:
  - `1` if the input is a [shadow](https://docs.blockly.com/guides/configure/toolboxes/preset/#shadow-blocks),
  - `2` if there is no shadow, and
  - `3` if there is a shadow, but it is obscured by the input.
  
  The second element of each array is either a block ID or an [array-structured block](#array-format).
- `fields` - An object associating field names with arrays. These arrays represent fields. The first element of each array is the value of the field. For some inputs, such as variable and broadcast dropdowns, there is a second element, which is the ID of the field's value.
- `shadow` - Whether the block is a [shadow](https://docs.blockly.com/guides/configure/toolboxes/preset/#shadow-blocks) or not.
- `topLevel` - `false` if the block has a parent and `true` otherwise.

Top-level blocks will also have `x` and `y` coordinates. Blocks with comments will also have a `comment` property with the comment ID.

#### Mutations

Some blocks will have an extra `mutation` property. This is an object with the following base properties:
- `tagName` - Always equal to `"mutation"`.
- `children` - Always an empty array.

`procedures_call` and `procedures_prototype`'s mutations have the following additional properties:
- `proccode` - The name of the custom block as a string.
  - Number/text inputs are represented as `%s`,
  - Multiline text inputs as `%m`,
  - Boolean inputs as `%b`,
  - JSON object inputs as `%o`,
  - JSON array inputs as `%a`,
  - Color inputs as `%r`,
  - Dropdowns as `%d`, and
  - Branches/C-mouths as `%c`.
- `argumentids` - A stringified JSON array of the IDs of the custom block's arguments.
- `warp` - `"true"` if the custom block runs without screen refresh.
- `global` - `"true"` if the custom block is for all sprites.
- `runinparent` - `"true"` if the custom block runs in the parent, `"false"` otherwise. `"null"` if `global` is `"false"`.
- `colour` - The color of the custom block.
- `output` - The return value of the custom block. Can be `auto`, `reporter`, `boolean`, `object`, or `array`.
- `dual` - `"true"` if the block is a [dual block](../extensions/advanced/dual-blocks.md).
- `return` - The call type enum representing the return type of the custom block.
  - `"1"` for regular reporters and blocks that don't return a value,
  - `"2"` for booleans,
  - `"3"` for JSON objects, and
  - `"4"` for JSON arrays.

`procedures_prototype`'s mutation has the additional two properties:
- `argumentnames` - A stringified JSON array of the name of the custom block's arguments, in order.
- `argumentdefaults` - A stringified JSON array of the default values for the custom block's arguments, in order.
  - This is `""` for string/number arguments,
  - `"false"` for booleans,
  - `{}` for objects,
  - `[]` for arrays,
  - `"#ff0000"` for colors,
  - The first element of the dropdown menu for dropdowns, and
  - `""` for branches/statements/C-mouths.
- `argumentdropdowns` - A stringified JSON array of dropdown option arrays. All dropdown options are strings.

`control_stop`'s mutation has an extra `hasnext` property, which is only `"true"` if the dropdown option is set to "stop other scripts in sprite".

The only blocks in NitroBolt's base palette with mutations are `procedures_call`, `procedures_prototype`, and `control_stop`.

```json example
{
  "opcode": "motion_movesteps",
  "next": null,
  "parent": null,
  "inputs": {
    "STEPS": [
      1, // The input is a shadow
      [
        4, // Number
        "10" // Value
      ]
    ]
  },
  "fields": {},
  "shadow": false,
  "topLevel": true,
  "x": 197,
  "y": 510
}
```

### Array Format

Some blocks are instead represented by arrays where the first element is an enum representing the type of block. These can still be constructed in the object format, as the backpack does, but upon usage, NitroBolt converts them to array format. Use the table below as a reference for array structure. The structure of each array is dependent on the first element.

<table>
  <tbody>
    <tr>
      <th>Block</th>
      <th>1<sup>st</sup> element</th>
      <th>2<sup>nd</sup> element</th>
      <th>3<sup>rd</sup> element</th>
      <th>4<sup>th</sup> element</th>
      <th>5<sup>th</sup> element</th>
    </tr>
    <tr>
      <td>Number</td>
      <td>4</td>
      <td rowspan="5">Value</td>
    </tr>
    <tr>
      <td>Positive number</td>
      <td>5</td>
    </tr>
    <tr>
      <td>Positive integer</td>
      <td>6</td>
    </tr>
    <tr>
      <td>Integer</td>
      <td>7</td>
    </tr>
    <tr>
      <td>Angle</td>
      <td>8</td>
    </tr>
    <tr>
      <td>Color</td>
      <td>9</td>
      <td>
        The color in hexadecimal format, preceded by a "#"
      </td>
    </tr>
    <tr>
      <td>String</td>
      <td>10</td>
      <td>Value</td>
    </tr>
    <tr>
      <td>Broadcast</td>
      <td>11</td>
      <td rowspan="4">Name</td>
      <td rowspan="4">Variable ID</td>
    </tr>
    <tr>
      <td>Variable reporter</td>
      <td>12</td>
      <td rowspan="3">The X coordinate, if the reporter is top-level</td>
      <td rowspan="3">The Y coordinate, if the reporter is top-level</td>
    </tr>
    <tr>
      <td>List reporter</td>
      <td>13</td>
    </tr>
    <tr>
      <td>Table reporter</td>
      <td>14</td>
    </tr>
  </tbody>
</table>

```json example
[
  14,
  "my table",
  "y{yax{#PvdhnSg1q3tXj",
  390,
  649
]
```

## Comments
A comment object has the following properties:
- `blockId` - The ID of the block that the comment is attached to. `null` if not attached to a block.
- `x` - the X coordinate of the comment in the workspace.
- `Y` - the Y coordinate of the comment in the workspace.
- `width` - The width, in pixels, of the comment.
- `height` - The height, in pixels, of the comment.
- `colour` - The color of the group, defined as a hex string.
- `minimized` - Whether the comment is collapsed or not.
- `text` - The text inside the comment.

```json example
{
  "comments": {
    "a": {
      "blockId": null,
      "x": 0,
      "y": 0,
      "width": 270,
      "height": 210,
      "minimized": false,
      "colour": "#ff5726",
      "text": "Hello, World!"
    }
  }
}
```

## Groups
A group object has the following properties:
- `title` - The name of the group.
- `colour` - The color of the group, defined as a hex string.
- `x` - the X coordinate of the group in the workspace.
- `Y` - the Y coordinate of the group in the workspace.
- `width` - The width, in pixels, of the group.
- `height` - The height, in pixels, of the group.
- `expandedWidth` - The width, in pixels, of the group when expanded.
- `expandedHeight` - The height, in pixels, of the group when expanded.
- `collapsed` - Whether the group is collapsed or not.
- `blocks` - An array of the IDs of blocks from the top of block stacks that are inside the group.

```json example
{
  "groups": {
    "Iv=dC6d?sPz)$fA.D6d.": {
      "title": "Group",
      "colour": "#ff5726",
      "x": 170,
      "y": 220,
      "width": 360,
      "height": 240,
      "expandedWidth": 360,
      "expandedHeight": 240,
      "collapsed": false,
      "blocks": [
        "b"
      ]
    }
  }
}
```

## Costumes
Each costume object has the following properties:
- `name` - The name of the costume.
- `bitmapResolution` - The costume scaling factor for bitmap costumes. All bitmap costumes are double resolution in NitroBolt.
- `dataFormat` - The file extension used for the costume.
- `assetId` - The [MD5](https://en.wikipedia.org/wiki/MD5) hash for the costume.
- `md5ext` - Essentially, the `assetId` followed by the appropriate file extension.
- `rotationCenterX` - The X coordinate for the center of rotation in the costume.
- `rotationCenterY` - The Y coordinate for the center of rotation in the costume.

```json example
{
  "costumes": [
    {
      "name": "costume1",
      "bitmapResolution": 1,
      "dataFormat": "svg",
      "assetId": "4d45a484633a5369e85831f9cb9c7a4e",
      "md5ext": "4d45a484633a5369e85831f9cb9c7a4e.svg",
      "rotationCenterX": 22.62,
      "rotationCenterY": 56.69
    }
  ]
}
```

## Sounds
Each sound object has the following properties:
- `name` - The name of the sound.
- `assetId` - The [MD5](https://en.wikipedia.org/wiki/MD5) hash for the sound.
- `dataFormat` - The file extension used for the sound.
- `rate` - The sample rate of the sound.
- `sampleCount` - The number of samples.
- `md5ext` - Essentially, the `assetId` followed by the appropriate file extension.

```json example
{
  "sounds": [
    {
      "name": "My Sound",
      "assetId": "6b1f15484dd5954a475c6e0fbce31754",
      "dataFormat": "mp3",
      "rate": 48000,
      "sampleCount": 730036,
      "md5ext": "6b1f15484dd5954a475c6e0fbce31754.mp3"
    }
  ]
}
```

## Assets
Each asset object has the following properties:
- `name` - The name of the asset. Note that this does not include the file extension.
- `lastModified` - A Unix timestamp representing when the asset was last modified.
- `dataFormat` - The file extension used for the asset.
- `assetId` - The [MD5](https://en.wikipedia.org/wiki/MD5) hash for the asset.
- `md5ext` - Essentially, the `assetId` followed by the appropriate file extension.
- `contentType` - The MIME type of the asset.

```json example
{
  "assets": [
    {
      "name": "file",
      "lastModified": 1797975235783,
      "dataFormat": "txt",
      "assetId": "5eb63bbbe01eeed093cb22bb8f5acdc3",
      "md5ext": "5eb63bbbe01eeed093cb22bb8f5acdc3.txt",
      "contentType": "text/plain"
    }
  ]
}
```
