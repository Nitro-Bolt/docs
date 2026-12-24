# Sprite File
Similar to the [project format](./project-file.md), NitroBolt's sprite file format (`.sprite3`) is a [ZIP archive](https://en.wikipedia.org/wiki/Zip_(file_format)).

Inside the archive, there will be two kinds of files. The first and most important file is the `sprite.json` file. This stores all sprite data and is the only required component. The file stores an object following the [target JSON specification](./target-json.md).

The rest of the files are costumes, sounds, and assets. Their name will correspond to their respective [MD5](https://en.wikipedia.org/wiki/MD5) checksum, followed by the appropriate file extension.
