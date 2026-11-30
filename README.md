# Inscryption64 hack
If you install too many mods, your game may crash because of a ram allocation error. This is because Inscryption is a 32-bit program, which means it can only allocate up to 4 gigabytes of ram. This hack turns Inscryption into a x64 game, meaning you no longer have a 4gb ram ceiling.

The ram ceiling is only on windows pc steam builds of the game. If you have the windows xbox game pass for pc, you will not have this problem.

## DISCLAIMER
THIS GAME DOES NOT CONTAIN ANY INSCRYPTION ASSETS.

Anyways, this disclaimer is actually important if you want to understand a little bit about how this hack works. Basically, it's a bunch of core files I've Frankensteinly stitched together from a few different sources to make this build. Unityplayer and mono are the only dll files compiled into x64 or x86 architecture besides plugins, which is what's mainly being replaced in this build. All other dlls are il and is compiled into assembly at runtime. Plugins were replaced with their x64 counterparts and renamed steamapi so I don't have to inject any code telling the game to use the new plugin (yes, I was lazy). The unity game executable was replaced with its x64 counterpart, borrowed from a different unity game with a similar unity version (2019.4.29f).

There is a small chance steam will detect your files are corrupted reinstalls the game. It should only happen once if it does. If not, you'll need to edit the game's acf file (app id is 1092790) which will hopefully stop it from auto updating on launch. If that doesn't work, then you can only play the game offline.

If you want to try doing this yourself instead of installing the files from this repository, you can do it by borrowing the same files shown in this repository from another unity game with a similar version (for example, slime rancher).

Hack partially based on [this blog post](https://m0rekz.github.io/blogspot/unity-32-to-64.html).

## Install notes
1. Drag and drop the files into your game directory and it'll work. Click replace all files for the ones it asks about.
2. Only works on windows using steam
3. Remember to change your bepinex to x64.

## How to check if you're running x64 or x86
1. go to task manager
2. right click on inscryption.exe and click "go to details"
3. After installing the hack, the program should look like the picture as seen below, where the program should say 64-bit instead of 32-bit.
<img width="738" height="32" alt="Screenshot_103censored" src="https://github.com/user-attachments/assets/c41195ef-3551-4cb4-b137-7e6934dccc36" />
