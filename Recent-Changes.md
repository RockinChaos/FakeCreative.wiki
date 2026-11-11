![](https://i.imgur.com/JYZGbXw.png)
---

<p align="center">
FakeCreative-v2.0.2-RELEASE
</p>

## Changelog

#### Added:

*   **Support 26.3** ([f3b89af](https://github.com/RockinChaos/FakeCreative/commit/f3b89af0075bf11542c1dc7379abccecba1fc3f2))


---

<p align="center">
FakeCreative-v2.0.1-RELEASE
</p>

## Changelog

#### Added:

*   **mob targeting preference** ([b1474fc](https://github.com/RockinChaos/FakeCreative/commit/b1474fc06a61748cb5d7dfc18898180450ac4d69))
*   **instant portal preference** ([74316b9](https://github.com/RockinChaos/FakeCreative/commit/74316b946c438585ddeb90599b4e74a59b64fd4b))
*   **Support 26.2** ([4b3d724](https://github.com/RockinChaos/FakeCreative/commit/4b3d7247435887e68cedef16b937d563984f0b5a))
*   **Support 26.1/26.1.1/26.1.2** ([6b6d527](https://github.com/RockinChaos/FakeCreative/commit/6b6d5276f0627685f04d50ae6270ced681c8b3b1))

#### Fixed:

*   **crafting tabs not restoring when exiting the end portal** ([41ba22b](https://github.com/RockinChaos/FakeCreative/commit/41ba22b91811d9ac3776d822e4aacff7f1db529b))
*   **remove creative tabs on death** ([1717ed4](https://github.com/RockinChaos/FakeCreative/commit/1717ed4959c594d07553126ea9f244d9b472ddf5))
*   **fix(listeners): keep player movement handling on the server thread** ([f8d912f](https://github.com/RockinChaos/FakeCreative/commit/f8d912f98620bf09230b0e6b053af327025314a1))
*   **fix(preferences): persist normalized numeric values** ([9d278dc](https://github.com/RockinChaos/FakeCreative/commit/9d278dc6f388e86baf13d4a2f47f2dc2f658e280))
*   **anvil container on 1.12** ([bda6a42](https://github.com/RockinChaos/ChaosCore/commit/bda6a426d0b86173865b054d77e4c7ef50dbd6f8))
*   **SkinsRestorer throwing errors** ([2c071ef](https://github.com/RockinChaos/ChaosCore/commit/2c071efcd77b7253b47544a4509cf45676858c38))
*   **fix(protocol): restore scheduling and reload safety** ([85ccbce](https://github.com/RockinChaos/ChaosCore/commit/85ccbcee78eb6559208ade9d2f523516c080e603))

---

<p align="center">
FakeCreative-v2.0.0-RELEASE
</p>

## Changelog

#### Added:

*   **Support 1.21.11** ([373c30d](https://github.com/RockinChaos/FakeCreative/commit/373c30dbc60f76b086528967db34c2d272fd843b))
*   **enable/disable gamemode command aliases** ([1c32a11](https://github.com/RockinChaos/FakeCreative/commit/1c32a1173d2be85acac1ae8fb447d04e93f7243c))
    *   You can now explicitly disable all gamemode command aliases.
*   **gamemode command aliases** ([e0bda5f](https://github.com/RockinChaos/FakeCreative/commit/e0bda5f34c08984ded287bdb315cdab955b4b48f))
    *   You can now change the default aliases for the gamemode command. 
    * The scope of the gamemode command has been narrowed to strictly handle gamemodes instead of including all FakeCreative commands. 
    *   Improved feedback messages notifying of incorrect gamemode and unknown target player.
*   **protect placements and drop placements** ([5fead36](https://github.com/RockinChaos/FakeCreative/commit/5fead36f51a786d8b04d055efa3c729e29b9b0e2))
    *   Implements Protect-Placements and Drop-Placements preferences. 
    *   Protect-Placements prevents other users from breaking your placed blocks. 
    *   Drop-Placements prevents blocks placed in creative from being dropped when broken. This overrides the block-drops preference, so you will not get the block if Drop-Placements is disabled. 
    *   These new preferences have been added to the config.yml as global preferences so you can easily protect all user builds and prevent creatively placed blocks from being dropped.
*   **middle click pick item** ([b5988e3](https://github.com/RockinChaos/FakeCreative/commit/b5988e3afc0f306314247aa68ae1553ebb1a265e))
    *   Minecraft 1.21.4+ introduces packets for middle-clicking a block or entity, allowing for identical functionality to real creative mode pick block. 1.21.4+ now disables the use of the pick item "stick" in favor of the middle click pick item.
*   **projectile, bucket, and consume count lock** ([7b5fb93](https://github.com/RockinChaos/FakeCreative/commit/7b5fb93e942d70c81245f797dbdfa20ab21d5ede))
    *   Throwing items like snowballs, shooting arrows, placing water or lava, picking up water or lava with an empty bucket, and consuming items like apples now properly locks the item count.
*   **individual perference permissions** ([e11c6a9](https://github.com/RockinChaos/FakeCreative/commit/e11c6a90713dfe94cd84a8a6be8519b9dcf90bd5))
    *   Adds permissions for each individual preference, allowing only specific preferences to be usable rather than all of them through **fakecreative.preferences**. 
    *   The following permissions have been added; `fakecreative.preference.flight`, `fakecreative.preference.flightspeed`, `fakecreative.preference.breakspeed`, `fakecreative.preference.food` `fakecreative.preference.health`, `fakecreative.preference.hearts`, `fakecreative.preference.hunger`, `fakecreative.preference.burn`, `fakecreative.preference.unbreakable`, `fakecreative.preference.blockdrops`, `fakecreative.preference.swordblock`, `fakecreative.preference.restore`, `fakecreative.preference.god`, `fakecreative.preference.goddelay`, `fakecreative.preference.inventory`, `fakecreative.preference.pickups`, `fakecreative.preference.selfdrops`, `fakecreative.preference.storage`, `fakecreative.preference.protection`, `fakecreative.preference.dropplacements`, and `fakecreative.preferences.*`
*   **translatable update messages** ([88904e8](https://github.com/RockinChaos/FakeCreative/commit/88904e828babf5ae79b80527f9d83d7e39ec0856))

#### Fixed:

*   **breaking entities not dropping outside creative** ([c647cec](https://github.com/RockinChaos/FakeCreative/commit/c647cec7f838f6d471b3d9a0ba58f2eed46491f6))
*   **skinsrestorer hang** ([ed38ae9](https://github.com/RockinChaos/FakeCreative/commit/ed38ae9b03d3e61f5112e817ad0253a414f1b24e))
*   **drop placements with itemframes** ([fad4601](https://github.com/RockinChaos/FakeCreative/commit/fad46019e5ef420979bb23bce3145b5ae84cda4c))
    *   Fixes projectiles dropping the itemframe when broken with drop placements disabled. Fixes items placed in itemframes dropping when damaged, with drop placements disabled.
*   **blank spots in creative Menu for Legacy Minecraft Versions** ([708092e](https://github.com/RockinChaos/FakeCreative/commit/708092e2339d595ec91255280537026c75e2711e))
*   **hotbar menu return button lore** ([2ea21fd](https://github.com/RockinChaos/FakeCreative/commit/2ea21fde0e5025eb5f890a79bab10d5035e73fc7))
    *   Fixes the lore for the return button when viewing the items for a saved hotbar.
*   **invulnerable on Minecraft 1.8** ([447ff67](https://github.com/RockinChaos/FakeCreative/commit/447ff67e319abe5781358243bfa1b55bbd994bba))
    *   Fixes an edge case when setting a player to god mode in Minecraft 1.8, which could cause an error to be thrown.
*   **ghost items** ([237f648](https://github.com/RockinChaos/FakeCreative/commit/237f6487b066111ced53c9d2a71e96cc805d1c3e))
    *   Fixes item ghosting on Legacy Minecraft Versions when interacting with the creative menu.
*   **pick item interacting with entities and containers** ([5426de2](https://github.com/RockinChaos/FakeCreative/commit/5426de2fd0dc60bec1c8ee2cb9ff4a6d4b937f6e))
    *   Prevents the pick item from being placed in entities and from opening containers when you are trying to pick item.
*   **persist data** ([5abf601](https://github.com/RockinChaos/FakeCreative/commit/5abf601ac6a640913efbabca1972c70da8262e57))
*   **health values** ([8cc7366](https://github.com/RockinChaos/FakeCreative/commit/8cc736632f405c773b99d69dd4da779f6a626d67))
    *   Fixes survival health value not properly being restored in some cases. Fixes extremely rare "Player tried to crash the server with a large health attribute" errors. This would primarily result in configuring creative health values that are higher than what is possible.
*   **silent gamemode changes** ([2d87fd6](https://github.com/RockinChaos/FakeCreative/commit/2d87fd6923cc4c8e48afa798996c54114b2197fc))
*   **infinite invulnerability** ([5e9d0f1](https://github.com/RockinChaos/FakeCreative/commit/5e9d0f14ae84993d25fbcf889027aab55697fdf0))
    *   Fixes an issue where the player remains invulnerable when hard reloading the server.
*   **clearing creative tabs** ([1cac0ea](https://github.com/RockinChaos/FakeCreative/commit/1cac0ead73fc1f639762576178ff818f3e3d2edb))
    *   Fixes an issue on newer Minecraft versions where creative tabs would be cleared but not restored.
*   **creative flight on world switch** ([2eaee81](https://github.com/RockinChaos/FakeCreative/commit/2eaee81ab68467960332c0bfaa87f35470ba7db2))
    *   Fixes players not being allowed to fly when switching worlds despite being in creative.
*   **creative tabs ghosting** ([1a98e14](https://github.com/RockinChaos/FakeCreative/commit/1a98e14a15fdfd7603ee11f76d145e4d6aef29da))
    *   Fixes invisible creative tabs on Legacy Minecraft Versions.
*   **offhand count lock** ([ca36e8e](https://github.com/RockinChaos/FakeCreative/commit/ca36e8e07bc37d6954f72823871a8aab3c903631))
    *   Fixes offhand item consuming blocks when placed in creative.
*   **storing items on entities** ([7a88ccc](https://github.com/RockinChaos/FakeCreative/commit/7a88ccc48e241e2170938b60231480ba52ed3b55))
    *   Fixes the fake creative item-store preference being applied while outside of the fake creative gamemode.
*   **folia delay ticks exception** ([c0b78bc](https://github.com/RockinChaos/ChaosCore/commit/c0b78bc661e9291ca52b02d5e9b173ed9b281c7a))
*   **windowId on paperspigot** ([4f0728a](https://github.com/RockinChaos/ChaosCore/commit/4f0728a51b3962978cd45ce5be26559e4b0ed793))
*   **database failure when isClosed not supported** ([63590ef](https://github.com/RockinChaos/ChaosCore/commit/63590ef7fec64d45a3d98a2494641e1faeebabcc))
    *   Fixes a major bug that prevented data from being fetched from the database when the isClosed method wasn't implemented in the specific sql driver version. 
    *   The fallback is to assume connections aren't closed to allow the statement to try executing. If it fails, the connection will then be assumed closed and tries to get the connection again.
*   **rendering menu pages that do not exist** ([cec60a0](https://github.com/RockinChaos/ChaosCore/commit/cec60a062cc82640075de3b628b21f5b5b768996))
*   **updateInventory** ([9abb123](https://github.com/RockinChaos/ChaosCore/commit/9abb123a5449f1ee999da02e4cefacb6ccbe1bcb))
    *   Fixes the updateInventory function in Legacy Minecraft Versions due to incorrectly not using the windowId. This fixes ghost items when viewing an open container.
*   **implement proper reflections caching** ([ed16760](https://github.com/RockinChaos/ChaosCore/commit/ed167601876713c5c38a08a7b8f67c69a2634fb5))
    *   Improves performance, especially on papers new on-the-fly remapping, which is not performant.

#### Changed:

*   **rework itemframe behavior** ([80c7d10](https://github.com/RockinChaos/FakeCreative/commit/80c7d10ba7add51d99e599853bf766807ce62d05))
*   **implement proper reflections caching** ([450083a](https://github.com/RockinChaos/FakeCreative/commit/450083ad7407ab7325f36aacb803401725a0ef56))
    *   Improves performance on server forks utilizing on-the-fly remapping.
*   **prevent use of blacklisted items** ([14605d4](https://github.com/RockinChaos/FakeCreative/commit/14605d4de6220747326607dae51bee5e51018083))
    *   If the player manages to get ahold of a blacklisted item while in creative, they will no longer be allowed to use it.
*   **rework break speed** ([e6232e0](https://github.com/RockinChaos/FakeCreative/commit/e6232e03b6b60633be8b0af0b33296e572e69ee2))
    *   Completely reworks block breaking, making it more reliable and functioning closer to normal creative. Implements entities into the break speed, allowing instant breaking of armor stands.
*   **tweak item cloning from creative menu** ([775d8b1](https://github.com/RockinChaos/FakeCreative/commit/775d8b1dbadec16656686a8f984abfa6164d6535))
    *   Tweaks the behavior slightly to be identical to how real creative mode functions.
*   **heavily rework pick item** ([62cd21b](https://github.com/RockinChaos/FakeCreative/commit/62cd21b975d3c9363866e921a00f4c31f26a7fed))
    *   Reworks the pick item to function a lot closer to real creative pick item. 
    *   Pick item will now be locked to the last hotbar slot. 
    *   Picked items will be given closest to the pick item slot whenever possible. 
    *   Fixes pick item on entities for Legacy Minecraft Versions.
*   **prevent null data** ([2094256](https://github.com/RockinChaos/FakeCreative/commit/2094256e6110530d43a17cbf3c6c4d7be4e20e64))
*   **reload will now refresh active creative players** ([8035fb1](https://github.com/RockinChaos/FakeCreative/commit/8035fb132c363cf2ac722e8529080f4ad5725e24))
    *   Executing the `/fakecreative reload` command will now refresh the settings of active creative mode players.
*   **handle menu edge cases** ([4750e90](https://github.com/RockinChaos/FakeCreative/commit/4750e90d4ae8f2f11e5a5bf0053fb3afa49b2e11))
*   **add new items to creative menu** ([87580a4](https://github.com/RockinChaos/FakeCreative/commit/87580a44f1c97cbaba374718995a44596916219f))
    *   Creative menu tabs have been updated to show newer items that have been added for their respective categories.

#### Removed
*  **ProtocolLib as soft depend** ([544744c](https://github.com/RockinChaos/FakeCreative/commit/544744c5cff6623ca5b3678025a661f44673d623))

---

<p align="center">
FakeCreative-v1.1.3-RELEASE
</p>

## Changelog

#### Added:
* Support 1.21.9/1.21.10 ([0cf25dc](https://github.com/RockinChaos/FakeCreative/commit/0cf25dcf8af03dda35da22e4d4c0ea2cdaffd2a8))

#### Fixed:
* cache isPaper and isFolia ([e051413](https://github.com/RockinChaos/ChaosCore/commit/e051413e6812f752ec82d536a734e0a71d146631))

---

<p align="center">
FakeCreative-v1.1.2-RELEASE
</p>

## Changelog

#### Added:

* Support 1.21.8 ([f69c45e](https://github.com/RockinChaos/FakeCreative/commit/f69c45e925b24e823aef97b21b1530a0cd8ad2ff))
* Support 1.21.7 ([5442290](https://github.com/RockinChaos/FakeCreative/commit/5442290c5497d791ac753b4468793b4a07d602b6))

---

<p align="center">
FakeCreative-v1.1.1-RELEASE
</p>

## Changelog

#### Added:

* Support 1.21.6 ([9abfc78](https://github.com/RockinChaos/FakeCreative/commit/9abfc787d14d287986be52c4e849df7d37673f61))

---

<p align="center">
FakeCreative-v1.1.0-RELEASE
</p>

## Changelog

#### Added:

* Support 1.21.5 ([3f79681](https://github.com/RockinChaos/FakeCreative/commit/3f79681bbbf7987dad966fda4ba9aec393adfa18))

#### Fixed:

* Wait for MySQL connection ([6248e32](https://github.com/RockinChaos/FakeCreative/commit/6248e32e662858ce1241c4785b26901c58ecc86f))
Now properly waits for the MySQL connection to establish while the server is starting up.
* ItemMeta is not PotionMeta ([54d6cd1](https://github.com/RockinChaos/ChaosCore/commit/54d6cd11fbef260e87cc8ee577c016d595f74abb))
* 1.21.5 Paper Spigot deobfuscation ([90230a1](https://github.com/RockinChaos/ChaosCore/commit/90230a101a4baf60348485a46f4fc9f28ad38c3a))
* SkinsRestorer proxy mode ([a6b191c](https://github.com/RockinChaos/ChaosCore/commit/a6b191c3dabc9d284f1462f9609f7ac81fc1586b))
    * Fixes the console spam regarding SkinsRestorer being in the unsupported proxy mode.


---

<p align="center">
FakeCreative-v1.0.9-RELEASE
</p>

## Changelog

#### Added:

*   1.21.4 Support ([0d7ae0c](https://github.com/RockinChaos/FakeCreative/commit/0d7ae0cdab841f4456f3f88e56223108d3d1c158))
*   menu translations ([33260b2](https://github.com/RockinChaos/FakeCreative/commit/33260b23ce44e03d43617b8f43a8abb860d18577))
*   Spanish translation ([28fa183](https://github.com/RockinChaos/FakeCreative/commit/28fa183bd1867130aaec1c0436cae0d7cf47746b))
*   German lang ([e4c9d67](https://github.com/RockinChaos/FakeCreative/commit/e4c9d675e9f2ada5eb7b2859da118c6be5b91e14))

#### Fixed:

*   database saving ([2cedc08](https://github.com/RockinChaos/FakeCreative/commit/2cedc08784072e14cde85feac62dd38a0dee8fdd))
    *   Some values were too large for the table columns.
*   table purging ([0ee9e53](https://github.com/RockinChaos/FakeCreative/commit/0ee9e5354ed8135105584154c50ccbdd8af98a5c))
    *   Tables failed to purge if a player argument was missing.
*   max health attribute ([11726cc](https://github.com/RockinChaos/FakeCreative/commit/11726cc395acdc59e7ee3bde844bf399e56eea9b))
    *   This was preventing players from returning to their normal max health when exiting creative.

#### Changed:
* Performance improvement ([71318ac](https://github.com/RockinChaos/ChaosCore/commit/71318ac98c7af587f53b011577ab1454ebfc5164))
  * Introduces class caching when using Reflections.


---


<p align="center">
FakeCreative-v1.0.8-RELEASE
</p>

## Changelog

**Added:**
* 1.21.2/1.21.3 Support ([97dc04d](https://github.com/RockinChaos/ChaosCore/commit/97dc04d0319007af74d2983cb4f1c51c440ab93e))


**Fixed:**
* Mertrics Logging ([d013bcf](https://github.com/RockinChaos/FakeCreative/commit/d013bcfaf9a301867a8b808732b17781b65ed2ee))
  * Setting Metrics-Logging to false in the config.yml ended up doing nothing because the value wasn't being checked programmatically.
* isInventoryEmpty compat ([8d2b60c](https://github.com/RockinChaos/ChaosCore/commit/8d2b60cde742189192d685b29a2eec033d297040))
  * Implements a fallback for when the #isEmpty method is missing from the Bukkit Inventory.
* memory usage ([5e6d899](https://github.com/RockinChaos/ChaosCore/commit/5e6d899a90b261e893a2caa9ddea80fe9a935eb6))
* anvil paper packet ([83e3575](https://github.com/RockinChaos/ChaosCore/commit/83e3575f93c0a669654f11b5d65e8635151595ca))
* SkinsRestorer API ([3eee1f8](https://github.com/RockinChaos/ChaosCore/commit/3eee1f8b0ee2973f9d20e6376deadffa0ed58527))
  * When SkinsRestorer is in proxy mode or stuck loading it throws errors when initializing.


**Changed:**
* GitLab to Jenkins ([ea7c6e0](https://github.com/RockinChaos/FakeCreative/commit/ea7c6e08f5c138fa02dc6bdc690b25501d4994cb))

---

<p align="center">
FakeCreative-v1.0.7-RELEASE
</p>

## Changelog

**Added:**
* 1.21 & 1.21.1 Support.
* Folia Support.
  * Folia is a new fork of PaperSpigot that adds regionized multithreading to the server.
  

**Fixed:**
* `/clear` (or related commands) removing creative tabs.
* `nms-version` check.
  * Would incorrectly say you're running an unsupported Minecraft version.
* `/fakecreative dump` causing the server to crash.
* Updates and force upgrades causing the server to crash.


---


<p align="center">
FakeCreative-v1.0.6-RELEASE
</p>

## Changelog

**Fixed:**
* 1.17.0 - 1.17.1 bug with not being able to join the server when defining a custom book item.
* Legacy PotionMeta bug.
  * ItemMeta was incorrectly specified in the reflection.
* Another VirusTotal false-flag.
  * This is very unlikely to happen again, the method has been entirely rewritten.
* Other Legacy Minecraft bugs.



**Changed:**
* Dump URL is now interactable.
  * Easier to copy the URL.


---


<p align="center">
FakeCreative-v1.0.5-RELEASE
</p>

## Changelog

**Added:**
* 1.20.5 & 1.20.6 Support.
* Self-Drops preference in the config.yml and per-player preferences.
  * You can now prevent players or individual players can specify the prevention of dropping items manually and on death while in creative.
  * You must add `Self-Drops: true` to your config.yml under the Preferences section to utilize this new feature.
* Item-Store preference in the config.yml and per-player preferences.
  * You can now prevent players or individual players can specify the prevention of storing items while in creative.
  * You must add `Item-Store: true` to your config.yml under the Preferences section to utilize this new feature.
 * Creative menu blacklisting.
   * You can now blacklist specific item materials from the creative menu.
   * This takes a list input of material names to be blacklisted.
   * You must add the following (new) `Settings` section to your config.yml to utilize this feature.
```
Settings:
  Creative-Blacklist:
    - BEDROCK
    - BARRIER
```

**Fixed:**
* Minor bugfixes.


---

<p align="center">
FakeCreative-v1.0.4-RELEASE
</p>

## Changelog

**Fixed:**
* SkinsRestorer API Bugfix.
  * Would simply prevent the skull preference from loading.



<p align="center">
FakeCreative-v1.0.3-RELEASE
</p>

## Changelog

**Added:**
* 1.20.4 Support.
  * Now officially supports all Minecraft versions from 1.8 - 1.20.4.
* `/fakecreative dump` command.
  * Automatically sends the user a dump URL that should be provided to the plugin developer for debugging.
  * This will easily speed up support times.

**Changed:**
* Major core recode.
  * Implements the Library ChaosCore which should now speed up the time it takes to update the plugin.
  * Once one plugin is updated, all plugins running this Library will automatically compile and have a functional snapshot.
  * Essentially less time waiting for an update.

**Removed:**
* Minecraft 1.7 support.
  * According to statistics, nobody is using this version and it was A PAIN to support.
  * There is no reason to be using this instead Minecraft 1.8 should be used to avoid combat mechanics...