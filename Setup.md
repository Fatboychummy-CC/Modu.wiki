# Setting up Modu

First off, you will want to download all of the main modules which are required for Modu to run, along with the rest of it's infrastructure.  Any modules in `modules/optional/` are, as expected, optional modules.

You can use something like [Apemanzilla's GitGet](http://www.computercraft.info/forums2/index.php?/topic/17387-gitget-version-2-release/), or you can wget each file manually like a mad-man.

## Requirements:

Modu requires a few things in order to boot.

1. A computer

2. A Manipulator

  * Requires a bound-to-you Chat Recorder module

    * The bound chat recorder IS a requirement, however, if you wish to use another mod's chat box to listen for messages, you can.  There are config options to change the listener.

Another thing which is semi-required is a bound-to-you Introspection module.  Modu can boot without one, but you will encounter some errors without one.

## Config

Modu, initially, will not hear anything you may say into chat.  This is because the initial config is set to listen for a player named `YOUR_MC_NAME`.

To change this, navigate to `data/InitData.lua` and change `owner` to whatever your IGN is.

You can also change the pattern which Modu listens for in your chats.

The message which is sent to the controller is defined by the following match-pattern:

* `pattern .. "(.+)"`

By default, `pattern` is set to `"^;"`.  This means that Modu will listen for any message prefixed by `;`, then remove the `;` and send the rest to the controller.

Examples:

* `;system -r` - reboot
* `;get someItem 23` - get 23 of someItem

You can also change what event Modu should listen for (for chat events), along with where the item cache should be stored.  It is recommended that you leave these two settings as default, unless you have modified Modu's modules.

