### Load tools and import actor reference
Install the Witcher 3 Tools and add them to your Maya Shelf. Click File->Create Reference... using the Maya menu. Load lambert.mb character. This can be downloaded from the mega folder inside the "entity" subfolder:
- [Mega Folder](https://mega.nz/folder/KMBHBQzZ#aLQCsUk0OZ50QSCJzWeuIw)

This character was created using the entity importer part of the tools. This uses "w2ent.json" files. Importing characters with all their face poses can take about a minute so it's best to save the character as a Maya scene file once you import it once. A tutorial for the w2ent files will be created once it's developed more.

The important thing is you have this "Witcher Name" in the extra attributes of the group and the skeleton is under the "lambert" name space (indicated by "lambert:" tag being next to every skeleton joint in the Outliner)
![](https://i.imgur.com/2ZHtCgQ.jpg)

"lambert_anim_skel" group is the most important thing here. It is the 94 bone "man_base" skeleton that drives everything and what you target all animations too. Lambert also has a humanIK setup for easy retargeting of motion capture and an IK control rig.
![](https://i.imgur.com/KM1cfrR.jpg)

[Retarget Video Cloud FF7](https://github.com/dingdio/witcher3-maya-animation/assets/4729750/da168cb8-e9c5-4250-a2ef-e53731e34aec)

### Load an animation to the actor
Click File->Import w2anims.json. Select an animation set that was exported from Wolven-kit.

[Full Cutscene in Maya](https://github.com/dingdio/witcher3-maya-animation/assets/4729750/cb79fe05-ef84-461a-ad61-eb230ef21dc2)

![](https://i.imgur.com/uCfAMdx.jpg)
Got to the "Animation Set" to load animations exported from the game.

### Baking Your Animation.
![](https://i.imgur.com/BtbyhUJ.jpg)
* Select all the joints of the animation skeleton
* Highlight the translate and rotation channels and bake the keys to 30fps.

### Baking without actor hack
If you want to target a skeleton that doesn't have an actor attribute such as an imported basic rig just add a ciri namesspace. ciri is the default namespace.
![](https://i.imgur.com/Ub9o9C0.jpg)

### Exporting baked animation
* IMPORTANT: Type in the path of your Target Rig. Just type it in if you don't want to import a new skeleton. Rigs for men and women are in the mega folder. Currently only animations targeted to men and women can be imported with Wolven-kit but this is just a UI issue that will be resolved soon. 
* Select target Actor on the left
* Type in your animation name
* Click export next to animation name
![](https://i.imgur.com/kqMr0r9.jpg)

This should then save the json file that can be imported into the game.

### Wolven-kit import
[Next Step With Wolven-kit](https://github.com/dingdio/witcher3-maya-animation/wiki/Importing-JSON-Animations-With-Wolven-kit)