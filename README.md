# Sprocket

A World mod (`"scope": "world"`) that adds a villager with a model of his own:
Sprocket, a lazy tin wind-up cat with a brass key in his back, whose
catchphrase is "clank". The game walks, turns and talks him with the cat's own
animations.

- `look/sprocket.acm` is his model, made from the glTF model
  `source/sprocket.glb` by the playac-mod tool.
- `villagers.json` names him, his species and personality, his look and his
  house, and `base`: Bob, the cat the save holds in his place.
- `talk.json` gives him lines of his own.

Without the mod, or on a GameCube, the town shows Bob in his house, with his
memories. Switch the mod back on and Sprocket is back.

## In the game

![sprocket](media/sprocket.webp)

Sprocket in town: his own model of tin blocks, a square face and brass hands and feet, bound to the cat's skeleton.

![walk](media/walk.webp)

He walks the town with the cat's own walk, his blocky arms and legs moving with the rig's joints.

![hello](media/hello.webp)

Meeting him for the first time: the game's lazy lines, with his name and catchphrase "clank" from villagers.json.

![ears](media/ears.webp)

A line of his own from talk.json, which comes up when he chats about nothing in particular.

[![Play the film](media/film.webp)](media/film.mp4)

The film (click the picture): A walk up to Sprocket by his house and a first talk: he asks if you have met, says "clank" and gives his name.

## His model

`"look": { "model": "look/sprocket.acm" }` gives him a model of his own
instead of pictures over the cat's body. Every species shares one skeleton of
26 bones, and the game fastens the model to it in one pose: the species
standing in the first frame of the villagers' idle. Every part of Sprocket is
weighted to one bone in that pose, so the game moves him with the cat's own
walk, run, turn and talk, and he is never animated by hand.

`source/sprocket.glb` is the model as glTF, and `look/sprocket.acm` is the
same model converted by the playac-mod tool. The model was written by a
program, the rigged villager script in the [tools folder](https://github.com/Play-AC-Online/playac-mods/tree/main/tools) of the
playac-mods repository, from boxes and tapered blocks, with the cat's bind
pose written into the script, so it can be made again byte for byte. In
Blender you start from the rig you download from the model viewer instead: see
"A villager's model" in
[MAKING-A-MOD.md](https://github.com/Play-AC-Online/playac-mods/blob/main/MAKING-A-MOD.md).

## The villager

`villagers.json` holds one villager, `sprocket`, so his key is
`example.sprocket:sprocket`. A town keeps him by that key.

- `species` and `personality` choose his skeleton, his walk and the game's
  own lines he says: a cat, and lazy.
- `base` is a villager of the same species the save holds in his place, here
  Bob, so he and Bob cannot live in one town at once.
- `house` is his wallpaper, carpet and furniture.
- `moves_in` lets him move in on his own, like any villager.

`talk.json` holds one pool in the `topic` place: small talk, the topic a
villager picks after the hello. `"villager": "Sprocket"` means only he says
them.

## Install

Download its ZIP from the
[cookbook](https://playaconline.com/modding/cookbook/), or from this
repository's release. In Play AC Online open **Settings**, then **Mods**, and
add the file under **Install from a file**. Then open the map editor's
villagers and swap him into a house, or wait for him to move in.

## Make your own

This repository is one mod, laid out the way the GitHub import wants it:
`mod.json` at the top, and a tag named for the version in `mod.json`.

1. Copy the repository to your own account.
2. Change `"id"` in `mod.json` to your own, like `yourname.sprocket`. Ids
   that start with `example.` are kept for these examples, so the import
   refuses them.
3. To change the model, export your `.glb` as `look/sprocket.glb` and delete
   `look/sprocket.acm`: `playac-mod check` and `playac-mod pack` convert it,
   and the ZIP holds the `.acm`. The GitHub import does not convert a `.glb`,
   so before you import, put the `.acm` from that ZIP back in `look/` and move
   the `.glb` to `source/`.
4. Tag the commit with the version, like `v1.0.0`.
5. Push the commit and the tag. Then, in the game, open **Settings**, then
   **Mods**, and scroll to **Share a mod**. Sign in, answer the age question
   and accept the mod rules the first time, and type the code from your
   authenticator app. **Import from GitHub** shows under the upload form once
   the code is accepted. Paste `github.com/<you>/<repository>@v1.0.0` there
   and choose **Import**.

Never rename the villager (`sprocket`) once a town holds him: a town keeps him
by his key.

The modding guide is at [playaconline.com/modding](https://playaconline.com/modding/),
with a [models guide](https://playaconline.com/modding/guides/models/) and a
[villagers guide](https://playaconline.com/modding/guides/villagers/).

`media/` holds the pictures and the film the cookbook shows, with their
captions in `media/media.json`. `.playac/screenshots/` holds the listing's
screenshots.

What goes in the mod's ZIP is decided by the pack rule, the same for
`playac-mod pack` and the GitHub import:

- Left out: this repository's own files. Those are this `README.md`,
  `CHANGELOG.md` (it is sent beside the ZIP as the listing's changelog),
  `LICENSE`, the whole `media/` folder with its pictures, film and
  `media.json`, the `source/` folder with the `.glb`, and the screenshots
  (`.playac` starts with a dot). The game ignores the same files in any ZIP.
- Kept: every other `.json` and `.acm` file.

## License

MIT, see [LICENSE](LICENSE).
