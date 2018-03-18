# Plugin files - explained (a.k.a Plugin configuration section)

## Table of contents
**Basic files**
* [arenas.yml](https://github.com/Plajer/Village_Defense/wiki/Plugin-files-explained#arenasyml)
* config.yml
* kits.yml
* [mysql.yml](https://github.com/Plajer/Village_Defense/wiki/Plugin-files-explained#mysqlyml)
* rewards.yml
* stats.yml

**Additional content**
* [Language and l10n (locale)](https://github.com/Plajer/Village_Defense/wiki/Plugin-files-explained#language-and-locales)
* Stats storage types

***

## Basic files

### arenas.yml
This file is only for in-game usage. It's not recommended to edit it while server is on!
File contains all informations about created arenas.

***

### mysql.yml
Here you can set up MySQL plugin configuration.
You need to enable MySQL first in **config.yml**. Set **DatabaseActivated** option to **true**.

**This is mysql.yml file with explanations of individual options.**
![](https://i.imgur.com/kH0ZMRZ.png)

## Additional content

### Language and locales
Plugin is 95% translatable via **language.yml** file.

![](https://i.imgur.com/WTG1CL2.png)

However, you can use localization support which was implemented in VD 3.

To change locale of plugin go to **config.yml** and modify **locale** value.

![](https://i.imgur.com/9ynpZAY.png)

**Valid localizations:**
* default (English)
* pl (Polish/Polski)
* de (German/Deutsch) (by Tigerkatze)