# The 3D Pokémon of a fan-made pinball game

On this branch, beside this repository's own files, `models.pack` is the file that the game downloads the first time it is run, and `CREDITS.md` its credits. Each version of it is a new commit; none is ever changed, since each version of the game asks for the file of one commit.

`models.pack` is made from 205 files of this repository (`models/opt/regular` on `main`). They were **changed** for the game: posed, turned and cut to the poses the boards show, their textures taken without loss from the files they were optimised from (kept in the same author's earlier [Sudhanshu-Ambastha/Pokemon-3D-api](https://github.com/Sudhanshu-Ambastha/Pokemon-3D-api)), some of them mended or painted over, some meshes simplified, and all of it converted to the game's own format and compressed. Nothing in it is taken from the pinball game's ROM.

- The models come from [Pokemon-3D-api/assets](https://github.com/Pokemon-3D-api/assets), by Sudhanshu Ambastha and contributors.
- 104 of the files name their author and licence: `CREDITS.md` lists them all, with a link to each. Two are CC BY-NC: this file is **not for commercial use**.
- Pokémon and its characters belong to Nintendo, Creatures Inc. and GAME FREAK inc. This is a fan project, with no relation to them.

To install it by hand (a console without a connection), copy `models.pack` into the game's data folder.

`models.pack`: 50,947,090 bytes, SHA-256 `82d67d3867581be9e17fe6edafc91b68bd72eae9b9331860f8535f028751dbea`
