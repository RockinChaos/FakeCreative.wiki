![](https://i.imgur.com/JYZGbXw.png)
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