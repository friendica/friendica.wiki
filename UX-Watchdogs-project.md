This project is about improving the User Experience (UX) and User Interface (UI) of Friendica.
Discussions about this are held on the [@UX-Watchdogs](https://fc.oscp.info/profile/ux-watchdogs) forum.

## Contents

<!-- MarkdownTOC autolink=true bracket=round depth=3 -->

- [Main focus](#main-focus)
- [Roadmap](#roadmap)
    - [Informational websites](#informational-websites)
    - [Friendica](#friendica)
    - [Friendica Directory](#friendica-directory)
- [How to join](#how-to-join)
- [Useful links](#useful-links)
- [Notable threads/pages](#notable-threadspages)

<!-- /MarkdownTOC -->

## Main focus

**Use Friendica's essentials to structure it better.**

Let's focus on the top problems Friendica solves for us and others. Their importance should reflect in the interface / user experience. The essentials should work well and be easy to configure. A collection of our top problems Friendica solves:

* combine multiple networks smoothly
* have a decentralized, federal social networking platform
* control our data
* share information / photos with friends (but not on FB et al.)
* read, write, comment stuff

Additionally, we want to learn more about user experience by watching newcomers use Friendica.

## Roadmap

This roadmap is defines the current priorities of what we want to work on UX wise.
It's not bound to any time-frame since everyone has their own lives to worry about.
If you want to help, this is a good place to find what you can work on.

### Informational websites

_Such as friendica.com and friendi.ca._

* Create new content to introduce users.
* Set up github pages to build a prototype together.

### Friendica

* Look for people (a team) who can make the new theme.
* Registration process
    * New design for the registration page.
        * Without OpenID support
        * [Like this](https://fc.oscp.info/proxy/f5/aHR0cDovL3NzLm9zY3AuaW5mby8yMDE1LTAyLTEzXzE1LTI2LTU3LnBuZw==.png) but explaining the directory.
* Searching
    * Rethink how search works for the user.
* Settings
    * [Proposal for better structure / groups of settings](https://github.com/friendica/friendica/issues/1340).
    * Plugins need better locations for their settings.
* Contact management.
    * Adding friends needs better process (maybe protocol changes?).
    * Managing friends (the /contacts page).
* Messages
    * Prepare changes for the post editor (simpler instead of WYSIWYG).

### Friendica Directory

* Integration with Friendica nodes
    * [Provide search API](https://github.com/friendica/dir/issues/10).
    * How should Friendica offer this search?
    * The scrape/noscrape fields need a review.
* Finding users with the directory
    * Show a recently active field?
* Finding open servers with the directory
    * [Beanow](https://fc.oscp.info/profile/beanow) working on this at [http://dir-fc.oscp.info/servers](http://dir-fc.oscp.info/servers).
    * More user friendly version of http://dir-fc.oscp.info/health
    * Add some helpful information to know which one to choose.
        * Privacy policy
        * HTTPS support
        * Important plugins "Supports Facebook"
    * One-click answer button: "I'm feeling lucky"

## How to join

If you would like to help with improving the Friendica UX/UI, here are some places to get started.

#### Github

On Github you can look for issues that need help.
Or if you have a UX issue that is not listed, [open a new one](https://github.com/friendica/friendica/issues/new).

* [Github label: UI/Theme](https://github.com/friendica/friendica/labels/UI%2FTheme)
* [Github label: UX](https://github.com/friendica/friendica/labels/UX)
* [Github label: needs-ideas](https://github.com/friendica/friendica/labels/needs-ideas)
* [Github label: needs-prototype](https://github.com/friendica/friendica/labels/needs-prototype)

#### @UX-Watchdogs

The forum where we organize this project is [@UX-Watchdogs](https://fc.oscp.info/profile/ux-watchdogs).
You can write to use there.

#### The Developers Manual

Didn't find what you were looking for? Perhaps you can find it in the [Developers Manual](https://fc.oscp.info/help/Developers-Intro).

## Useful links

* [Github label: UI/Theme](https://github.com/friendica/friendica/labels/UI%2FTheme)
* [Github label: UX](https://github.com/friendica/friendica/labels/UX)
* [Github label: needs-ideas](https://github.com/friendica/friendica/labels/needs-ideas)
* [Github label: needs-prototype](https://github.com/friendica/friendica/labels/needs-prototype)

## Notable threads/pages

**Recent**

* [Meeting minutes: Friendica UI/UX meeting (Feb 18, 2015)](https://fc.oscp.info/display/ux-watchdogs/241851)
* [Meeting minutes: Friendica UI/UX meeting (Feb 05, 2015)](https://fc.oscp.info/display/588792858559570357954d3ebd8014bc)
* [Meeting minutes: Friendica UI/UX meeting (Jan 22, 2015)](https://fc.oscp.info/display/685083621164165066754c3c11417def)
* [What if... (one interface?)](https://fc.oscp.info/display/693356191175156108854b6332f58802)
* [[Walkthrough Friendica Pages]]

**Older**

* [[Mobile Interface Proposal]]
* [[UX Interface Improvements]]
* [@UX-Watchdogs: Planning our first move](https://fc.oscp.info/display/ux-watchdogs/276)
