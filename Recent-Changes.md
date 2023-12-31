![](https://i.imgur.com/JYZGbXw.png)
---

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