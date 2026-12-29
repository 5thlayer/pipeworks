![Pipeworks](https://raw.githubusercontent.com/5thlayer/pipeworks/main/publish/pipeworks-cover.png)

Pipeworks is a simple fluid logistics mod. It adds pipes, a storage tank, a pump to draw fluid from a source and an outlet to place it in the world.

## Why?

Because I wanted my own fluid logistics for the -Works mods suite. Nothing special here, simplicity rules.

**NeoForge, Minecraft 26.1.2 only.** Pipeworks is early work, so please report any issues you find on [GitHub](https://github.com/5thlayer/pipeworks/issues).

To play Pipeworks beside every other FactoryWorks mod, install the [FactoryWorks Showcase](https://www.curseforge.com/minecraft/modpacks/factoryworks-showcase) modpack from CurseForge.

> **Pipeworks is built for modpacks and other mods.** It registers no fluid and no machine. It carries whatever fluid another mod puts in, as Beltworks carries any item, and the creative pipe lets you try it with nothing else installed.

## Features

- **Pipes and a storage tank.** A pipe holds 100 mB and a tank 25,000 mB by default, Factorio's volumes; `pipeworks-server.toml` sets both, for the pipes and tanks placed afterwards. Pipes draw an arm toward each pipe, tank or port they link to, and toward any block beside them that holds fluid. Tanks that touch share their contents as one tank, their capacities added, as pipes do.
- **Buckets.** A bucket, or any mod's item that holds fluid, used on a pipe or tank fills or empties its segment. A full one empties only if the segment has room for all of it and holds that fluid or none; an empty or part-full one fills from the segment. In creative the item is left as it is.
- **One fluid per segment.** A pipe or tank that would join two segments holding different fluids is refused, with a message saying so.
- **Breaking splits fairly.** Breaking a pipe, tank or port splits its segment by capacity, and the broken block takes its share of the fluid. Segments are saved with the world and keep their fluid while their chunks are unloaded.
- **See the level.** A storage tank shows how full its segment is, in fifteen steps, as fluid of the right colour in its glass. Tanks that touch draw as one tank, filling from the bottom tank up. With [Jade](https://www.curseforge.com/minecraft/mc-mods/jade) installed, looking at a pipe, tank or port shows its segment's fluid, amount and capacity.
- **The creative pipe.** `pipeworks:creative_pipe`, in the Works creative tab, keeps its segment full of the fluid its screen sets. Click its slot with a bucket, or any item holding a fluid, to set it, and with an empty cursor to clear it. With JEI or EMI installed, a fluid can be dragged onto the slot.
- **A Pump.** `pipeworks:pump` draws a still source block beside it into its segment. A source in the fluid tag `pipeworks:infinite_sources`, water by default, is left in place and gives 1,200 mB a second; any other is taken whole, as a bucket would, once the segment has room for 1,000 mB.
- **An Outlet.** `pipeworks:outlet` sets its segment's fluid down as a source block in the space it faces, a bucket's worth at a time, once that space is empty or replaceable. It never picks fluid up.
- **An in-line pump.** `pipeworks:inline_pump` sits between two runs and moves fluid from the run behind it to the run in front, 1,200 mB a second by default (`inlinePumpRate` in `pipeworks-server.toml`). Through them it reaches other mods' tanks and machines that only hold fluid and never push or pull it: the run behind draws from every one it touches, and the run in front fills every one it touches, a cauldron included. A closed side keeps one out; a run between two in-line pumps only passes fluid on. It faces away from you as you place it, and a stick turns it round.
- **Dismantle and drag-laying.** Pipes are a [Groundworks](https://github.com/5thlayer/groundworks) Dismantle Family and are laid by its Stretch: sneak-click a pipe with a pickaxe, then click another to take up the run between them. To lay a line of pipes, aim with a pipe in hand and press Stretch (`N` by default) to start it, press it again to add an anchor, and click where it ends; a press in the air clears it.

Not yet: pipe-to-ground.

## Gallery

Pipeworks carries a gallery of its features: one working scene each, with a sign naming it, built in rows of three north and east of where you stand. It is a datapack in the jar, **Pipeworks Gallery**, off until you turn it on in a world's Data Packs screen or with `/datapack enable "mod/pipeworks:gallery_pack"`. Then `/function pipeworks:gallery/build` builds every scene, and `/function pipeworks:gallery/<scene>` one of them, such as `outlet`; clicking a scene's sign builds it again. A function needs cheats in single player (on at world creation, or Open to LAN with cheats) or operator rights on a server. Pipeworks registers no fluid, so the scenes use water and lava. The gallery clears the ground it builds on and changes nothing else; it adds no recipes, loot or worldgen.

## For pack authors

- **Closing a pipe's sides.** A pipe's side can be closed, to keep two runs apart or cut a pipe off from a block holding fluid. A right-click on a pipe with an item in the item tag `pipeworks:closes_sides` toggles the side clicked. The tag ships a stick; a pack replaces the tag to name other items, or adds to it and keeps the stick. Opening a side that would mix two fluids is refused.

## For mod authors

- **Ports.** A block entity joins the segments beside it by implementing `FluidPort` (`io.github._5thlayer.pipeworks.api`) and calling `FluidPorts.join(this)` from `onLoad`. Its block calls `FluidPorts.leave(level, pos)` when removed, and it fills and drains the segment through `FluidPorts.segment(level, pos)`, a NeoForge `ResourceHandler<FluidResource>`. A pipe or tank also exposes that handler as `Capabilities.Fluid.BLOCK`, except on a closed side.
- **Planning pipes.** `FluidPipes.wouldLink` and `FluidPipes.wouldDrawArm` read what a pipe placed at a position would link to and draw, for a mod that lays pipes for the player. `FluidPipes.toggle`, `close`, `open` and `isClosed` close sides from a mod's own tool.
- `CHANGELOG.md` lists what each version changed for a mod building against it.

## Dependencies

**Groundworks** `0.8.0` or later in the 0.8 series is required, and is a separate download. **Jade**, **JEI** and **EMI** are optional, as above.

## Art

The pipe, tank and creative pipe models and textures are from [Oritech](https://github.com/Rearth/Oritech) v1.2.12 by Rearth, CC0 1.0 by its `LICENSE.md`. They are renamed and retextured to Pipeworks' ids, with the textures' copper retinted to iron grey; none is from the ArtOfTecharium or unused-textures sets its README credits under other licences.

The Pump's and the Outlet's textures are tiles from Malcolm Riley's [unused-textures](https://github.com/malcolmriley/unused-textures), CC BY 4.0, retinted to the pipe's slate and iron grey, with the ring of Oritech's fluid duct, CC0 1.0, laid over the faces that join pipes. `tools/machine_textures.py` writes them. `REUSE.toml` records each file.

## Developing

A 5thlayer Module: a mod its Consumers, other Modules or a pack, read from the local maven repository by version. See `GLOSSARY.md` for the domain glossary. `sh ./gradlew build` runs the JUnit tests on a plain JVM, and `sh ./gradlew runGameTestServer` the game tests headless. The segment rules are `segment/SegmentGraph`, with no Minecraft types, so they are tested without a world.

## License

MIT, with the art above under CC0 1.0. Source is on [GitHub](https://github.com/5thlayer/pipeworks).
Releases are on [Modrinth](https://modrinth.com/mod/F854p8ec) and [CurseForge](https://www.curseforge.com/projects/1730637).
