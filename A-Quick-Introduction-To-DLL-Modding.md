

This tutorial is basically a WTFModLoader adaptation of Sheep-y's [tutorial](https://github.com/Sheep-y/Modnix/wiki/DLL-Mod-Quick-Start) for Phoenix Point modding.

It is intended as a short introduction for any beginner interested in creating DLL mods for Wayward Terran Frontier: Zero Falls.
Basic C# knowledge is required.


## How DLL modding works

For most games without official mod support the modding community uses [Harmony](https://github.com/pardeike/Harmony) library to change game code on-the-fly during runtime. With it, multiple mods can modify the same method and work together. Harmony has several types of patches: Prefix, Postfix, Transpiler, Finalizer, Reverse Patch

**Prefix** runs before the patched method. It is mainly used to change input parameters and object states, but can also totally replace/bypass the method, preventing the original and other prefixes from being executed.

**Postfix** runs after the patched method. It is mainly used to change outputs, append logic, or clean up after Prefix. Postfix patches always run and cannot be disabled by Prefix patches.

**Transpiler** patches are not methods that are executed together with the original but instead are called in an earlier stage where the instructions of the original are fed into the transpiler so it can process and change them, to finally output the instructions that will build the new original.

**Finalizer** patch is a static method that handles exceptions and can change them. It is the only patch type that is immune to exceptions thrown by the original method or by any applied patches. The other patch types are considered part of the original and may not get executed when an exception occurs.

**Reverse Patch** patches your own methods instead of foreign original methods. To use it, you define a stub that looks like the original in some way and patch the original code onto your stub which you can easily call from your own code. You can even transpile the result during the process. It is useful for calling private methods in their original form or modify them with your own code.

## Researching the game code

To modify the game code you will have to research what exactly you want to change.

To examine the original code you can use any decompiler, i recommend using [dnSpy](https://github.com/0xd4d/dnSpy#readme).

Most of the game code is contained within WTF.exe, you can start by searching for ingame text surrounding the game element that you want to change or any logical name for a method/variable that it could possible contain.

For example, let's say that you want to replace the version text in the main menu with your own text, you type in "version" into the dnSpy search. Along the results you will find a variable named "version" in the class "CoOpSpRpG.CONFIG"
"Analyse" it in submenu after you right click the search result. It looks like this variable is used by CoOpSpRpG.RootMenuRev2.Draw(GameTime, SpriteBatch) : void, which renders the main menu.

Now you have different options, what you can do:

1. Replace the value of "version" variable before RootMenuRev2.Draw gets executed (prefix patch)
2. Let RootMenuRev2.Draw run without drawing the version text, then run your own code to draw the text. (prefix and postfix patch )
3. Replace RootMenuRev2.Draw with your own code entirely. (prefix patch)


## Starting a new mod

Install and launch [Visual Studio](https://visualstudio.microsoft.com/) (not VS Code). During setup, pick the ".NET desktop development" workload (not Game development).

Create a new project of type "Class Library (.NET Framework)". (Not WPF, not App, not Control, not .NET Standard, not .NET Core.) When done, you should see a vanilla Class1.

Download and install the latest release of [WTFModLoader](https://github.com/BlackteaGit/WaywardTerranFrontierModLoader/releases).

In Solution Explorer, right-click ["References"](https://docs.microsoft.com/en-us/visualstudio/ide/managing-references-in-a-project?view=vs-2019), browse WTF.exe and add it. Select the new reference and set "Copy Local" to False. Same goes for "MonoGame.Framework.dll" and "WTFModLoader.dll".

Still in Solution Explorer, right-click the project, select "Manage NuGet Packages". Find "Lib.Harmony" and Install the version 2.X.X. Again set its Copy Local to False.

Optionally, rename Class1, change namespace, and fill in Assembly Information, such as mod title, your name, copyright etc. [Build](https://docs.microsoft.com/en-us/visualstudio/ide/building-and-cleaning-projects-and-solutions-in-visual-studio?view=vs-2019) the project to make sure there is no error.

Now you can start writing your mod code.

### Mod interfacing
Define your patch class as an interface of IWTFMod class from WTFModLoader.dll, you will also need to specify the loading order priority of your mod (Low, Normal, High).

```
using HarmonyLib;
using CoOpSpRpG;
using WTFModLoader.Manager;
using WTFModLoader;

namespace Hello_World
{
 public class VersionPatch : IWTFMod
    {
      public ModLoadPriority Priority => ModLoadPriority.Normal;
    }
}
```
### Mod Initialiser
Add this method to your patch class. You will need to add Harmony to using directives.

```
namespace Hello_World
{
 public class VersionPatch : IWTFMod
    {
      public ModLoadPriority Priority => ModLoadPriority.Normal;

      public void Initialize()
        {
            // create new harmony instance
            Harmony harmony = new Harmony("blacktea.HelloWorld");

            // harmony will execute all classes with [HarmonyPatch] tag.
            harmony.PatchAll();
        }
    }
}
```
This method will be called by WTFModLoader when the game launch. It asks Harmony to find and apply all patches in your mod, which we will create soon.


### Patch code

The "easy" way to create a Harmony Patch is to create one class for each patched method and annotate them.
For example, this is how you create a prefix patch for RootMenuRev2.Draw, where you replace the value of CONFIG.version with your own text before the method run:

```
 // This tag allows Harmony to find this class and apply it as a patch.
 // "RootMenuRev2" the name of the class that we apply our patch on, "Draw" is the method we want to patch
 [HarmonyPatch(typeof(RootMenuRev2), "Draw")]

    // Class can have any name.
    public class RootMenuRev2_Draw
    {

        //run this method as prefix
        [HarmonyPrefix]

        //the patch method must be static
        private static void Prefix()
        {

            // Change version text
            CoOpSpRpG.CONFIG.version = "Hello, World!";
        }
    }
```

### Using postfix
Now, that was the simplest solution for replacing the version text in main menu with our own text.
Another more advanced solution would be bypassing the draw call during the execution of the original method and drawing the version text with our own code, after the original method run. We can clear the value of CONFIG.version in a prefix patch, let the draw call execute with empty text and draw our own text in a postfix patch. While it makes practically no sense in this case, it could be a useful example for many other cases.

```
 [HarmonyPatch(typeof(RootMenuRev2), "Draw")]
    public class RootMenuRev2_Draw
    {
        [HarmonyPrefix]
        
        // we are using a special harmony variable __state as argument, which can transfer data between prefix and postfix patches
        // including ref before the argument will allow us to address the variable by reference so its value can be changed outside our method
        private static void Prefix(ref string __state)
        {

            // saving the original value of version to restore it in the postfix patch
            __state = CoOpSpRpG.CONFIG.version;

            // clearing the value of version to "bypass" the draw call
            CoOpSpRpG.CONFIG.version = "";
        }

        // harmony will run this method after the original method run
        [HarmonyPostfix]

        // adding ref SpriteBatch batch to the arguments will allow us to use the variable batch from the arguments of the original method
        // to access static variables of the current class "___" should be added to exact name of the variable "versPos"
        private static void Postfix(ref SpriteBatch batch, Vector2 ___versPos, string __state)
        {

            // restoring the original value of version allowing it to be used in other methods unmodified.
            CoOpSpRpG.CONFIG.version = __state;

            // Draw code copy from the original method, allowing us to draw our own version text on top of the original draw call.
            batch.Begin(SpriteSortMode.Immediate, BlendState.NonPremultiplied, SamplerState.PointClamp, DepthStencilState.None, RasterizerState.CullCounterClockwise, SCREEN_MANAGER.spriteBasic, null);
            SCREEN_MANAGER.spriteBasic.CurrentTechnique = SCREEN_MANAGER.spriteBasicScreen;

            // modified draw call with our own text
            batch.DrawString(SCREEN_MANAGER.FF10, "Hello, World!", ___versPos, CONFIG.textColorDark);
            batch.End();
        }

    }
```
For this code to work, you will need to add MonoGame.Framework.dll classes to using directives. ( "using Microsoft.Xna.Framework.Graphics;",
"using Microsoft.Xna.Framework;") Once done, the mod is functionally complete.


To patch multiple methods, simply create multiple patch classes.

Full Code
```
using HarmonyLib;
using CoOpSpRpG;
using WTFModLoader.Manager;
using WTFModLoader;
using Microsoft.Xna.Framework.Graphics;
using Microsoft.Xna.Framework;

namespace Hello_World
{
    public class VersionPatch : IWTFMod
    {

        public ModLoadPriority Priority => ModLoadPriority.Normal;
        public void Initialize()
        {
            Harmony harmony = new Harmony("blacktea.HelloWorld");
            harmony.PatchAll();
        }

    }


    [HarmonyPatch(typeof(RootMenuRev2), "Draw")]
    public class RootMenuRev2_Draw
    {
        /*
        [HarmonyPrefix]
        private static void Prefix()
        {
            CoOpSpRpG.CONFIG.version = "Hello, World!";
        }
        */

        [HarmonyPrefix]
        private static void Prefix(ref string __state)
        {
            __state = CoOpSpRpG.CONFIG.version;
            CoOpSpRpG.CONFIG.version = "";
        }

        [HarmonyPostfix]
        private static void Postfix(ref SpriteBatch batch, Vector2 ___versPos, string __state)
        {
            CoOpSpRpG.CONFIG.version = __state;
            batch.Begin(SpriteSortMode.Immediate, BlendState.NonPremultiplied, SamplerState.PointClamp, DepthStencilState.None, RasterizerState.CullCounterClockwise, SCREEN_MANAGER.spriteBasic, null);
            SCREEN_MANAGER.spriteBasic.CurrentTechnique = SCREEN_MANAGER.spriteBasicScreen;
            batch.DrawString(SCREEN_MANAGER.FF10, "Hello, World!", ___versPos, CONFIG.textColorDark);
            batch.End();
        }

    }


   }

```


### Deploy
In Visual Studio's toolbar, change build config from "Debug" to "Release". This helps make your mod smaller and faster.

Build the project. If nothing goes wrong, right-click the project and open in File Explorer. Go to bin\Release, and you should see a DLL file.

This is your mod.


Add this file to your "Mods" directory and launch the game to see it works. (If there are lots of DLLs, you forgot to set "Copy Local" to False.)



### Mod metadata
WTFModLoader uses metadata to identify patches and resolve any dependencies or conflicts between mods, check the compatibility with the current game and WTFML version. To define the properties of your patch, simple create a text file with exact same name as your mod file and change the file extension to .json 

Your file should have the following structure:
```
{
  "Name": "Hello World",
  "Description": "Changes the version text in main menu.",
  "Version": "1.0"
}
```
If you want to add any dependencies to your mod:
```
{
  "Name": "Hello World",
  "Description": "Changes the version text in main menu.",
  "Version": "1.0",
  "Dependencies": [
    {
      "Name": "Non-Existent Mod",
      "Version": "1.2",
      "Name": "Another Non-Existent Mod",
      "Version": "0.2"
    }
  ]
}
```
Please visit the [Mod Format Documentation](https://github.com/BlackteaGit/WaywardTerranFrontierModLoader/wiki/Mod-Format-Documentation) page to learn how to define conflicting mods and version checks.

### Final Notes

You can check my github repositories for more examples, most of my mods will be available with source code there
https://github.com/BlackteaGit?tab=repositories

Harmony's PatchAll throws on errors. The Patch method allows far more control.

Very short methods may be inlined on the fly; its patches would not run. Must modify every method that call it.

Official Harmony documentation: https://harmony.pardeike.net/articles/intro.html

A good summary of Harmony functionality:
https://outward.gamepedia.com/Advanced_Modding_Guide/Hooks

A Guide on how to use Reflection for accessing private fields and methods:
https://outward.gamepedia.com/Advanced_Modding_Guide/Reflection