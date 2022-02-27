![](https://i.imgur.com/JYZGbXw.png)
---

<p align="center">
FakeCreative-v1.0.1-RELEASE
</p>

## Changelog

**Added:**
* Support for Minecraft 1.18 & 1.18.1.
* Updated ProtocolLib.

**Fixed:**
* Health scale bugfix
* Legacy Material Registration
  * If a legacy material was detected it would cause a major lag spike.
* Inventory restoring bugfix.
* Direction bug when trying to pick block a block that had a half block or entity on top such as snow.
  * Pick block now results in the exact block the player is looking at.

**Changed:**
* Preferences functionality.
  * Now functions better.