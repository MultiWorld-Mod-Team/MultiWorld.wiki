Custom Mod Load World (or Custom mod generate in map) is world generate type in this mod.
This world generate type can be random mod or group of mod to use in world generate in that time.

## World setting
If not have setting for your world. this mod will random one mod from mod list to use in world generate.
You should to create setting for you world.

Setting Step
1. Go to Workshop > Manage Mod > Mod config > MultiMap World > Beta and click Open World Setting Button.
2. Open file `ModList.json` to check mod name list.
3. Create setting file for you world like this `<world_name>.json` and open that file
4. You can add setting like this
```
{
   "Global": ["Remnants","WombatQOL"],
   "Group":{
       "CalamityMod":["CalamityMod","InfernumMode"]
   }
}
```
5. Save file and go to create world page in game.
6. Rename world to setting file name and setting you world option
7. Click "Create Multi World" to open multi world option and click button until see "Custom mod generate in map" and click "Back"
8. Click "Create" and done

## File setting syntax
File World setting is json file and use syntax json but must have 2 keys in setting
1. "Global": key for group of mod name, mod name in this group will load in every map
```
{
  "Global": ["<mod_name>"]
}
```
2. "Group": key for group of mod group, you can add mod group in this group  for load all of mod in same group in one map
```
{
  "Group":{
    "<group_name>":["<mod_name1>","<mod_name2>"]
  }
}
```

You can get mod name from `ModList.json` file