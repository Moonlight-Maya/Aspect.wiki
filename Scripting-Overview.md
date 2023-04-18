# The Language

Aspect's scripting is done using [PetPet](https://github.com/Moonlight-Maya/PetPet), a language that was developed specifically for use in this mod. The upside of creating a new language was that we could easily tweak the design of the language to conform to what's best for Aspect, but the downside is that there aren't very many resources available on learning the language. As such, providing resources for learning the language is something that's being prioritized. The grammar is generally outlined in the [language repository](https://github.com/Moonlight-Maya/PetPet), and having knowledge of some other programming languages will help you here. Soon there will be a Discord server as well, where people will be able to ask and answer questions about PetPet and Aspect.

# Lifecycle of a Script

As mentioned in the [Using Aspects](https://github.com/Moonlight-Maya/Aspect/wiki/Using-Aspects) page, scripts are written as `.petpet` files in your aspect's `scripts` folder. The only automatically executed file is `main.petpet`. When your Aspect is first loaded in, the `main.petpet` script will be run. During this time, certain objects (commonly referred to as APIs) will be available in the script environment as global variables. These may evolve over time.

When your *aspect* is first loaded, the following objects are present:
- `models`: A table containing various types of bbmodel references.
  - At this point in the script, only `models.world` is present. This is because the other models depend on the existence of the user entity.
- `events`: A handler which contains all of Aspect's [events], which can have functions added to them that will be executed at a later time. Registering things to these events is the way to cause things to happen at later stages in the lifecycle.
- `require`: A function which can be called with one string as an argument, say `"hello"` as an example. When called, it will find the script in your `scripts` folder called `hello.petpet`, and run that script file if it has not already been run. This is how you can have multiple script files execute: simply `require` them from your `main.petpet` script.

Eventually, the aspect will find out your Minecraft world. When this happens, your currently occupied Minecraft world will be stored in the global `world` variable, and the `events.world_change` event will be activated.

The next wave of changes occurs when the *entity* is loaded. Aspects can be loaded without having an actual entity attached to them. Once the entity loads, the following things will happen in this order:
- The `user` global variable will be set to the entity wearing the aspect.
- The `vanilla` global variable, containing the [Vanilla Renderer API], will be set.
- `models.entity` will be initialized, containing the bbmodel references for your entity models.
- The `events.user_init` event will be activated.
- The `events.user_load` event will be activated.

Each (client) tick, the following happens:
- If your world has changed since the last tick, `world` will be updated and `events.world_change` will be activated again.
- If the user has become unloaded since the last tick:
  - `events.user_unload` will be activated.
  - The global variable `user` will be set back to `null`.
- If the user has become loaded since the last tick:
  - The global variable `user` will be set to the entity.
  - `events.user_load` will be activated (but *not* `events.user_init` - that one only happens once ever).
- If the user entity is now loaded, then `events.tick` will be activated.
- If there is a currently loaded world, then `events.world_tick` will be activated.

Each frame, the following happens:
- All aspects will have the `events.world_render` event activated with one parameter, the [Tick Delta].
- The world model parts are actually drawn for all aspects.
- For each entity that is actually rendered, `events.render` is called for that entity's equipped aspect.

That's quite a bit to keep track of, but as long as you keep in mind during what times of script you're allowed to access certain things, you should be alright. The vast majority of the code done by your scripts will be adding functions to events. At the very beginning of the execution time, not much is available to you. You will need to register to events, so that later on, once things become available, you can make use of them.