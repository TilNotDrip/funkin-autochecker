# Funkin' Auto Checker
Checks for outdated Funkin' Mods for you!

## How to use:
Create a class that extends BaseMod and adjust it.

This is an example of a Gamebanana mod.

```haxe
package my.package;

#if funkin_autochecker
import funkin.autochecker.mod.GamebananaMod;
#end

class MyMod #if funkin_autochecker extends GamebananaMod #end
{
  #if funkin_autochecker
  public function new()
  {
    super("polymod-mod-id", "TypeOfMod/submissionId");
  }
  #end
}
```
