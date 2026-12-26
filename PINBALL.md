# The 3D Pokémon of a fan-made pinball game

On this branch, beside this repository's own files, `models.pack` is the file that the game downloads the first time it is run, `models-gb.pack` the one it downloads only for who adds the tables of the Game Boy's pinball, and `CREDITS.md` the credits of both. Each version of them is a new commit; none is ever changed, since each version of the game asks for the files of one commit.

They are made from 308 files of this repository (`models/opt/regular` on `main`). They were **changed** for the game: posed, turned and cut to the poses the boards show, their textures taken without loss from the files they were optimised from (kept in the same author's earlier [Sudhanshu-Ambastha/Pokemon-3D-api](https://github.com/Sudhanshu-Ambastha/Pokemon-3D-api); all but 12, still as they are on `main`), some of them mended or painted over, some meshes simplified, and all of it converted to the game's own format and compressed. Nothing in them is taken from the pinball game's ROM.

- The models come from [Pokemon-3D-api/assets](https://github.com/Pokemon-3D-api/assets), by Sudhanshu Ambastha and contributors.
- 139 of the files name their author and licence: `CREDITS.md` lists them all, with a link to each. The others belong to their respective authors, whom their files do not name. Some are CC BY-NC: these files are **not for commercial use**. Those under CC BY-SA stay under it as they are changed here.
- Pokémon and its characters belong to Nintendo, Creatures Inc. and GAME FREAK inc. This is a fan project, with no relation to them.

To install them by hand (a console without a connection), copy them into the game's data folder.

- `models.pack`: 50,947,090 bytes, SHA-256 `82d67d3867581be9e17fe6edafc91b68bd72eae9b9331860f8535f028751dbea`
- `models-gb.pack`: 29,254,484 bytes, SHA-256 `6be502889ebc6f2b4ce6e4f53ca72762f57e1a3a77b37f06aba9a8b7209a5823`
