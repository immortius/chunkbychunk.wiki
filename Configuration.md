Chunk By Chunk's configuration can be found in 2 places:

```defaultconfigs/chunkbychunk.toml``` - this is the location of the config that will be applied to any new worlds that are created. This is also the configuration modified in game through the mods menu (in forge, or in fabric with the Mod Menu mod installed).

```[world]/serverconfig/chunkbychunk.toml``` - this is where world specific configuration is stored for each world or save. This cannot be modified in game, as changing some settings will result in unpredictable results.
