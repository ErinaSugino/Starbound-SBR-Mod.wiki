Frequently asked questions about the mod and its usage.<br>
In the following, `Sexbound Reborn` will be abbreviated to `SBR`.

__________

<details><summary><h3>What's the difference between the two downloadable versions?</h3></summary>
Every stable public full release build of the mod is shipped in two different versions - the `source` and `packed` version.

The `source` version contains the full mod as a raw folder structure with all source files in their default state. This version gives full access to source code and assets and is aimed to be used by other modders who want to learn about specifics of or work with the mod, make changes or develop new features.

The `packed` version is what normal users are mostly used to - the main part of the mod is packed into Starbound's .pak archive file, with the source code of the scripts and the structure of all the bigger config files further minified. This saves a fair bit of disk space and loading time, however makes this version of the mod completely unsuable for modification. In order to retain customizability, this version of the mod includes a "second mod" which exposes Sexbound Reborn's main config files in a clean format for users to edit them without meddling with the mod itself.
</details>

<details><summary><h3>What are the patches for in the releases?</h3></summary>
SBR changed a lot of things and added just as many new ones compared to original Sexbound. These changes include general reworking of core mechanics and API features. That, compared with the high frailty of Lua modding when it comes to code changes, results many mods that were designed for original Sexbound to not work with SBR.

Since it takes time to adjust said other mods to work with the new system, especially considering many of the old creators aren't around to work on their mods anymore, I created patches myself to make certain mods work with Sexbound Reborn. These patches are minimalistic in nature and generally limited in ability - since they can only change files of the target mod, not remove them entirely - but offer compatibility with SBR out of the box.

If you want to use one of the mods that a patch exists for together with SBR and said mod has not yet been update to have native compatibility with SBR, you will *need* to download the corresponding patch too. These patches are setup as their own mods, so you will just have to install them the same way you install SBR. Installing the patch without the corresponsing source mod will throw an error on startup of Starbound.
</details>

<details><summary><h3>Why does SBR have so little compatibility?</h3></summary>
Progress requires change. And especially with Lua modding and the way most mods in the Starbound community handle code changes to other mods, this system is way too frail to *not* break stuff with every change.

Sexbound was designed as an API - a core module required for every other mod that wanted to use its features. Change anything in this very core and every other mod relying on it will have to adapt too. Even then, many of the still popular mods in the adult modding community are all over the place, originally created for many different versions of Sexbound. With the way these mods patch into it, overriding the code back and forth with older and newer iterations it's a wonder for many of them to still work in the first place.

SBR, however, drastically changed many core features of the old API. Changes that, if they get partially overwritten with older iterations of Sexbound via older addon mods will break entirely. This makes all the mods doing such things generally incompatible, until they get updated to work with SBR or an external patch created for them.

I worked on version 1.0 for SBR with the intend to make the three biggest still actively used mods compatible from the get go. Everything else is deemed incompatible until proven otherwise or fixed. This is a drastic step back for some people with their functional modpacks, **however**, opposite to original Sexbound I will also help working on creating compatibility with more and more mods over time to bring back all the old content people are used to. Though this will obviously take more time.
</details>
