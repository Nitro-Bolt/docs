# Cloud Variables

NitroBolt uses [TurboWarp](https://turbowarp.org)'s cloud variable server by default, which can be used to create projects that interact with the cloud.

A cloud variable is a special type of variable that is stored on the cloud. Updating it on one client updates it across all clients. These variables have more limitations than regular variables:
- Length limit of 100,000 characters
- Can only store numbers

Additional restrictions on cloud behaviors include the following:
- Cloud variables can be updated once every 0.1 seconds.
- Sensing colors or motion using the video sensing extension is disabled when cloud variables or custom extensions are used
- Cloud variables become "disabled" when the project is opened in the NitroBolt editor, meaning they stop receiving and sending updates to the cloud. This is to preserve project safety.
- On the web version of NitroBolt, cloud variables will not work until the project is [packaged](../distribution/packager.md). On [NitroBolt Desktop](https://desktop.nitrobolt.org), cloud variables sync between all other NitroBolt Desktop windows on the computer until the project is packaged.
- Please do not use cloud variables to make unmoderated chat rooms.
- There are no public cloud variable history logs.

:::warning
Cloud variables are currently saved for up to 30 days of inactivity. This is experimental and may change, so cloud variables should not be treated as permanent storage.
:::

## Bots and custom clients

TurboWarp allows bots and custom cloud clients, but requires them to identify themselves and use the service responsibly. See [TurboWarp's advanced cloud variable documentation](https://docs.turbowarp.org/cloud-variables#advanced) for protocol details, User-Agent requirements, project IDs, connection management, buffering, and debugging guidance.
