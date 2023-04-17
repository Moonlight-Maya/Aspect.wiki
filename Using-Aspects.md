The purpose of this page is to teach you the purpose of what exactly an aspect *is*, and once you have an aspect, it will teach you how to use it.

## What is an Aspect?

An aspect is a collection of models, textures, scripts, and other data, all bundled together in one folder in a certain format. 
- Models are provided in the `.bbmodel` format used by Blockbench.
- Textures are in the `.png` format.
- Scripts use the programming language [PetPet](https://github.com/Moonlight-Maya/PetPet), which was made intentionally for Aspect. Following the link and viewing the README will give a basic tutorial, though there will also be plenty of examples on this wiki in the sections on creating your own aspects.

### How are the files organized?

In your `.minecraft` folder, create a folder called `aspect`. This is where all of your aspects will be located.
Inside the `aspect` folder is where you will create new aspects. An aspect consists of the following files:

- `your_aspect_name_here` - The name of the aspect's folder is how you will refer to it later on.
  - `entity` - This folder will contain `.bbmodel` files that define *entity* parts. This means they will be positioned to follow the entity using the aspect.
  - `world` - This folder will contain `.bbmodel` files that define *world* parts. Unlike entity parts, which follow the user, world parts are positioned with respect to the Minecraft world itself, independent of where the aspect's user is.
  - `textures` - Contains your `.png` files you wish to load. Aspect will load textures from exactly two places: inside this folder, and from the json of `.bbmodel` files. There isn't much benefit to this folder's existence at the moment, but many things in Aspect are built with planning for the future in mind. Later on, this will have more importance.
  - `scripts` - Contains your script files, with the extension `.petpet`. Unlike Figura, which (by default) automatically runs all scripts in an arbitrary order, Aspect only runs one: `main.petpet`. Other scripts are run *through* `main.petpet` by using the `require()` function.
  - `aspect.json`. This file does not do anything at the moment, but like the `textures` folder, it is built with planning for the future in mind. It is necessary for all aspects to contain a file called `aspect.json`, even if the file is completely empty, just to act as a signal that this folder is meant to contain an aspect.

To reiterate, once you've created this folder called `your_aspect_name_here`, you will want to place it inside your `.minecraft` folder like so:

- `.minecraft`
  - `aspect`
    - `your_aspect_name_here`
      - `aspect.json`
      - `...etc...`

## Equipping Aspects

Aspects are currently managed in-game through the use of commands in chat. The following five commands are available: 
- `/aspect equip <name>`. This will set your player entity's aspect.
- `/aspect put <name>`. This will set the aspect of the entity you're aiming at.
- `/aspect putall <name>`. This will set the aspect of every loaded entity in the world.
- `/aspect clear`. This will remove the aspects from all entities.
- `/aspect run <code>`. If you have an aspect equipped, this will run the given Petpet code in that aspect's environment. 

Replace `<name>` with `your_aspect_name_here`, or whatever you titled your folder.
If all goes well, your models will appear on the entity and your scripts will begin running!