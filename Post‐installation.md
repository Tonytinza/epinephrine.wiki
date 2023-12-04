## Changing Minecraft settings
Epinephrine has preset settings, but that doesn't mean you shouldn't change them to fit your own needs.

To start off, change your render distance. The higher the number is, the further out you can see; this comes at a cost of less FPS depending on how high you set it. For low-end systems, 4-8 chunks is ideal. Mid-range systems will perform well with 8-16, and high-end systems are usually fine with any render distance. I recommend also setting the max shadow distance to the same as your render distance.

After those two, you can tweak simulation distance. The higher this number is, the more entities, blocks, etc. are ticked. This number should usually be fine when set to the default (5 chunks), however if you have large farms and such you may want to set it to 8-12 chunks.

By default, V-Sync is disabled, and unless you are encountering bad screen tearing, it should stay off. If you do happen to encounter screen tearing, use Adaptive V-Sync or turn it on.

In the quality section, graphics quality is set to fast. If you are not on a low-end system, this can be changed to fancy. This setting affects leaf transparency, weather particles, and others. Particles is set to minimal by default, and again if you are not on a low-end system this can be set to all. The extra section allows for more control over particles as well.

## Allocating memory
Before doing this, you must first check how much memory your system has. On Windows, it's as simple as opening Task Manager, going to the performance tab, and then looking under the memory tab. On Linux, it's assumed you already know how to do that. 😉

Allocating more memory to Minecraft can significantly increase performance, but you must know what you are doing. I recommend allocating 4-6 GB (4096-6144 MB) depending on if you have added any mods to the modpack yourself. If you have a low amount of memory (8 GB or under), you should be careful about how much you give to Minecraft.

Once you've decided how much memory to allocate, you have to actually allocate it. In the Modrinth App, you need to go to the modpack's instance, click the options tab, scroll down to "Java memory", click "Override global memory settings", and then input the amount of memory you wish to allocate. It is important to note that it is in MB, and not GB. To figure out the amount you're going to allocate in MB, simply multiply the number by 1024. For example, 4 GB is 4096 MB because 4 x 1024 = 4096. For other launchers, they may have guides on how to do so.