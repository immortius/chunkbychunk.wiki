Chunk By Chunk's configuration can be found in 2 places:

```defaultconfigs/chunkbychunk.toml``` - this is the location of the config that will be applied to any new worlds that are created. This is also the configuration modified in game through the mods menu (in forge, or in fabric with the Mod Menu mod installed).

```[world]/serverconfig/chunkbychunk.toml``` - this is where world specific configuration is stored for each world or save. This cannot be modified in game, as changing some settings will result in unpredictable results.

In both cases the configuration has the same format - it is a toml ([Tom's Obvious Minimal Language](https://toml.io/en/)) with the following sections and options.

## ChunkGeneration

```enabled``` - true|false - if false, entirely disables the sky/sealed generation of Chunk By Chunk. Probably mostly useful either if wanting to have both normal and Chunk By Chunk worlds in the same Minecraft install, or for mod packs wanting to use the World Scanner and nothing else.

```seal_world``` - true|false - if true, the overworld will be generated as a bedrock heightmap. Otherwise the overworld will be generated as an empty skyworld.

```synch_nether_chunk_spawn``` - true|false - if true, the nether will be generated as an empty space with a sea of lava and bedrock ceiling, with chunks spawning synchronized with being spawned in the overworld. That is, whenever an overworld chunk is spawned the overworld chunk that it would connect to in the nether will be spawned if missing.

```spawn_new_chunk_chest``` - true|false - if true, enables the spawning of a chest at the bottom of chunks containing items as configured below.

```spawn_chest_in_initial_chunk_only``` - true|false - if true, the chest will only spawn in the first chunk spawned in the overworld.

```use_bedrock_chest``` - true|false - if true, the chest will be a special bedrock chest that can only be opened if the number of blocks above it in the chunk is below a desired amount (configured below in the BedrockChest section). 

```chest_contents``` - ChunkSpawner | WorldCore | WorldCrystal | WorldForge | UnstableChunkSpawner - The item that will be found in the chest.

```chest_quantity``` - 1 to 64 - the quantity of the item that will be found in the chest.

```min_chest_spawn_depth``` - -64 to 128 - the minimum (lowest) depth the chest can be found at.

```max_chest_spawn_depth``` - -64 to 128 - the maximum (highest) depth the chest can be found at.

```initial_chunks``` - 1 to 9 - how many chunks will initially be spawned in the overworld.

