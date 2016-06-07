# Welcome to the ChunkMapper wiki!


Here I will attempt to document the execution structure of the Multiplayer ChunkMapper service, as well as the map generator, plant distribution, geology, animals and other components that make up ChunkMapper.


## Animals : 

Animals appear to be placed via the MobWriter class. The only place I have seen this used is in the RainfedCrops class, which is in turn used in sync with the GlobcoverManager class during map generation.

Farm Types appear to be chosen at random, as FarmTypeReader seems to suggest. Additional logic could be introduced to more realistically distribute animal populations. As it is, wandering into a farmland tends to result in too many animals being generated.

Whether or not this means that unvisited areas with lots of animals will drastically increase memory usage or not remains to be seen. 

I am currently attempting to add Pigs to the farm types list, testing has not taken place yet.



## Plants:

Plants are distributed through the region information retrieved through Globcover.

The list of vegetation types are listed in enumeration/Globcover.java , and as you can see are somewhat limited in description.

We will need to combine this information along with a source for earth biome distribution, as well as plant type distribution based on lon/lat coordinates to more realistically produce biomes. 

As it stands, jungle trees do not appear to be generated where one might expect them to.

Regardless, updating the wildlife globally will be a massive effort in the art department. Schematics exported via McEdit appear to be compatible, although this has not be tested.

It appears the trees come from this pack -> http://www.planetminecraft.com/project/native-trees-of-europe-template-repository-1779952/ , although I'm not sure why the schematic extensions are given the filetype ".myschematic". Maybe this is a naming convention? 

I would like to test renaming the format to ".schematic" to see if the files still load properly, and if importing McEdit schematics will still work.

Need to ask author how he created schematics, as loading the generated ones into mcedit doesn't seem to work.


## Geology:

OreMap.java has a massive list of ores, which should be trivial to convert to their respective tekkit equivalents. 

