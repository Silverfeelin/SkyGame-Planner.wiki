Not a developer, but still interested in contributing?  
Simply creating an issue to let us know a spirit tree is missing or incorrect already helps a lot, but you can go one step beyond and provide the spirit tree without any programming knowledge!

It is recommended to create or modify spirit trees on a computer. Although the spirit tree editor should work fine on mobile, it can be quite tedious to use.

# Type of spirit tree

Before you start, please consider what type of spirit tree you're trying to create or modify.

## New spirit trees

If a spirit tree is missing, you can create your own in the [Spirit Tree Editor](https://sky-planner.com/spirit-tree/editor) (also accessible from Menu > Spirits > Create spirit tree).

## Modifying spirit trees

If a spirit tree has changed, you can make changes to the tree.

* For small revisions, such as corrections to wrong data, the existing tree should be modified.  
  For example, if the website shows a price of 45 candles while the in-game price is 55 candles.  
* If a spirit tree changes in Sky, or a spirit revisits, then a new version of the tree should be created.  
  For example, when a Traveling Spirit appears or when a Season Guide starts charging 3 candles for their hearts.

To modify or copy a spirit tree, access the "Edit tree" button from the menu in the top right of any spirit tree:

![Image](https://github.com/user-attachments/assets/5026289b-9ad3-47a3-88c4-5272effeece4)

In the prompt that appears, press "Yes" or "OK" to clone the spirit tree when you're planning on making a new version of the tree. Press "No" or "Cancel" to modify the existing tree instead.

![Image](https://github.com/user-attachments/assets/0eb5bacb-3373-4e8e-b7c8-3e32e7c797ad)

# Editor

## Nodes

In the spirit tree we call each item a "node". The node refers to the position in the spirit tree and the price it costs to unlock the attached item. The node belongs to the spirit tree while the item (such as a cosmetic) can potentially be found on multiple spirit trees.  
In the example below, two different nodes are shown for the same Sassy Drifter stance.

![image](https://github.com/user-attachments/assets/8e1d6a76-888d-455d-b4b4-6f78789ac1a6)

## Modifying nodes

* To add a node, first click on any node followed by the Left/Top/Right connection buttons. This will attach a new node in the given direction.
* To remove a node, repeat the above step. You will be warned as this will remove **all** nodes connected to the given direction.
* To swap two nodes, drag and drop the nodes.

### Changing prices

To set the price for a node, first click on the node to highlight it and then enter the cost and currency type next to the spirit tree. Make sure you hit the Apply button.

### Changing items

* To choose an item for the highlighted node, scroll down and click on an item from the items list.
* If you're looking for a specific item you can select an existing spirit by opening the "Spirit trees" section. Then, click on any item inside of these trees.
* Add new items from the "Special items" section.
  * Example 1: a season spirits visits for the first time. A new Wing Buff is introduced.  
  You should choose the Wing Buff from the Special items section.  
  * Example 2: a season spirit revisits for the second time. The Wing Buff should be reused from their previous visit.
* When new cosmetics are introduced, they might not be available yet in the item list. You can add new items by opening the "Custom items" section. Please refer to the [Custom items](#custom-items) section below for more information.

# Custom items

If an item is not yet available in the Sky Planner, you can add it yourself. To get started, open the "Custom items" section and click on the "Add" button.

**Item name**  
The name of the item. In a lot of cases the exact name of the item is not known. Consult the <a href="https://sky-children-of-the-light.fandom.com/wiki/Sky:_Children_of_the_Light_Wiki" target="_blank">Sky: Children of the Light Wiki</a> if you're not sure about the name.

For most spirit cosmetics, it is recommended to use the name of the spirit and the type of the cosmetic. For example, "Pointing Candlemaker Hair".

**Item type**  
The type of the item. In most cases this is pretty straightforward. Please check closely in which closet the items are located.

| Item type        | Sky closet Icon |
|------------------|-----------------|
| Hair accessory   | Sunlight Hat    |
| Head accessory   | Hermit Horns    |
| Face accessory   | Glasses         |
| Necklace         | Bow tie         |
| Held             | Harp            |
| Furniture        | Shelf           |
| Placeable Prop   | Cup             |

**Emote level**  
When adding emotes, you can choose the level of the emote. For multiple levels, you can add one and then duplicate it to quickly add the other levels.

**Item subtype**  
The subtype adds context to some items. In most cases this can be left empty.

| Item subtype | Description |
|--------------|-------------|
| Instrument   | For items that can be used as an instrument. |
| FriendEmote  | For emotes that are specific to friends (i.e. Handshake). |

**Item group**  
The group adds context for the availability of the item. In most cases this can be left empty.

| Item group  | Description |
|-------------|-------------|
| Elder       | For items that are only available from the Elders. These typically cost ascended candles. |
| SeasonPass  | For items that are available from the Season Pass. This group should be used for everything locked behind the Season Pass, except for the ultimates. |
| Ultimate    | For ultimate items that are available from the Season Pass. The season pendant also belongs to this group. The other items part of this group typically cost season hearts. |
| Limited     | For items that are not planned to return. This group typically covers items as part of a collaboration or a limited time event. Items that have returned on a special occassion still belong to this group (i.e. TLP Sword Outfit). |

**Icon link**  
A link to an image of the item icon. Please refer to [Preview images](#preview-images).

**Preview image link**  
A link to an image of the item preview. Please refer to [Preview images](#preview-images).

### Preview images

The Sky Planner website has received permission from the admins of the Sky: Children of the Light Wiki to use their images. For icons and preview images, please copy the link from the wiki. You can do this by right-clicking on the image and selecting "Copy image address".

You should get an address that looks like this: `https://static.wikia.nocookie.net/sky-children-of-the-light/images/a/a1/MemoryWhisperer-2.png/revision/latest?cb=20241011083652`

![image](https://github.com/user-attachments/assets/648c4173-5c0b-44b4-a6d9-cfb26a3421f6)

If you can not source an image from the wiki, a placeholder will suffice. You can upload the image to a free image hosting service such as [Imgur](https://imgur.com/). Just make sure you use a direct link or the icon will not load properly. Ultimately, the image will likely be replaced once one is available on the wiki.

# Saving

When you're done with the spirit tree, you can press the "Export data" button. Please attach this JSON file with your new issue! If you're creating multiple spirit trees, please attach all of them in a single issue.

### [Create a new issue](https://github.com/Silverfeelin/SkyGame-Planner/issues/new?template=spirit-tree.md)
