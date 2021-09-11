# Mod Interface

The code injected by the WTFModLoader injector searches for assemblies in the Mods directory in the root of your game directory. Any type available in those assemblies which implements IWTFMod will be instantiated dynamically and then initialized using the IWTFMod.Initialize() method.

In order to assure compatibility with the mod loader please make sure your mod class contains a parameterless/default constructor.

Example of DummyMod.dll
```
using WTFModLoader;
using WTFModLoader.Manager;

namespace MyDummyMod
{
    public class DummyMod : IWTFMod
    {
        public ModLoadPriority Priority => ModLoadPriority.Normal;
        public void Initialize()
        {
            
        }
    }
}
```
# Mod Metadata

Any mod may optionally ship with a metadata file which should be named similarly to the mod's containing assembly. The expected extension for these files is .json. As an example, if I ship a mod with a DLL named DummyMod.dll then the metadata file should be named DummyMod.json.

Mod Metadata Format
The mod metadata format is simply the ModMetadata class found in WTFModLoader/WTFModLoader/Manager/ModMetadata.cs serialized to JSON. There are seven main fields:

-string Name
-string Description
-string Version
-List<ModMetadata> Dependencies
-List<ModMetadata> Conflicts
-string Gameversion
-string Loaderversion

Each field may be filled in any form that Newtonsoft.JSON will deserialize. For example, you do not need to insert an object which matches the Version class structure.

Example Metadata File
```
{
  "Name": "Example Metadata",
  "Description": "This is an example metadata file for a non-existent mod.",
  "Version": "1.0",
  "Dependencies": [
    {
      "Name": "Another Non-Existent Mod",
      "Version": "1.2"
    }
  ],
  "Conflicts": [
    {
      "Name": "Incompatible Mod",
      "Version": "0.1"
    }
  ],
  "Gameversion": "0.9",
  "Loaderversion": "0.2"
}
```

Default Mod Metadata
If the mod loader cannot find or cannot load an appropriate metadata file for a mod, then it will create a fake, default, metadata. This is done by using the mod class's fully qualified type name for the Name field and the version "0.0" for the Version field.

No other fields are defaulted.

# Mod Author

You can define the author of your mod by setting "Author": "" attributes:

DummyMod.json
```
{
  "Name": "Dummy Mod",
  "Version": "1.0",
  "Dependencies": [
    {
      "Name": "RootDummyMod",
      "Version": "1.2",
      "Author": "blacktea"
    }
  ]
}
```
# Mod Description

You can add description of your mod by setting "Description": "" attributes:

DummyMod.json
```
{
  "Name": "Dummy Mod",
  "Version": "1.0",
  "Dependencies": [
    {
      "Name": "RootDummyMod",
      "Version": "1.2",
      "Author": "blacktea",
      "Description": "This is a dummy mod"
    }
  ]
}
```

# Mod Dependencies

The Dependencies field in the mod metadata file is of type List<ModMetadata>. What this means is that as long as you provide objects which can deserialize to the ModMetadata class then the mod loader will be happy with them.
If you don't want to make your mod dependant on other mods simply don't add the Dependencies field to your metadata file.

Dependency Resolution
Dependencies are weakly linked with other mods. The mod loader scans the dependencies defined in your mod metadata and compares them to all other mods waiting to be loaded. It does a simple string comparison on the provided name as well as an quality check on the provided version for your dependency. Both fields must match exactly to the mod metadata of the mod you are dependent on.

Please note that dependencies are not guaranteed to be loaded before the given mod. The dependency resolution, in its current state, only determines dependency existance. That means that you should wait until all mods are loaded and instantiated before attempting to access other mod classes in order to prevent unintended behavior.


Example
If my mod DummyMod is dependent on RootDummyMod then I would define my metadata file as such:

DummyMod.json
```
{
  "Name": "Dummy Mod",
  "Version": "1.0",
  "Dependencies": [
    {
      "Name": "RootDummyMod",
      "Version": "1.2"
    }
  ]
}
```
Note: The dependency defined in this case must exactly match the Name and Version in the metadata file for RootDummyMod. If the mod does not define a metadata file then a default one is loaded (more on that in Mod Metadata).

# Mod Conflicts

The optional Conflicts field has the same type as Dependencies and is resolved in similar manner. For every loaded mod the mod loader scans all mods for metadata which is defined as conflicting. It will comapre the Name field and Version field to all given conflict definitions. If any of them is found, the mod will not be loaded.


Example:
If i know that my DummyMod calls methods that are patched by Incompatible Mod and Another Incompatible Mod, which for example will result in setting instance variables from those mods before instance initialization, then I would need to prevent loading my mod if the conflicting mods are present. I would define my metadata file as such:

DummyMod.json
```
{
  "Name": "Dummy Mod",
  "Version": "1.0",
  "Conflicts": [
    {
      "Name": "Incompatible Mod",
      "Version": "0.1",
      "Name": "Another Incompatible Mod",
      "Version": "0.7"
    }
  ]
}
```

# Mod Game Version

This optional field can be used to define a version of the game, which is required for the mod. In the current build you have two options to define game version requirement for your mod. You can define the exact game version that your mod supports, or you can define from which version on the game will be compatible with your mod.
 
The first option will be useful if a new game patch is released, which no longer supports your mod. Until you can provide an updated version, you can mark your mod with the last game version it is compatible with. With any other version of the game the mod loader will not load your mod.
The second option can be used to define the earliest compatible game version. The mod loader will assume that any game version with greater number then the defined is supported and will load you mod based on this assumption.

To define the single compatible game version I copy the full version string from the game. For example if the last/only supported version for my patch has the version label "0.6.3.05 Fish Extract" in main menu, then this is what I define in my metadata. Any other version of the game will not load the mod.

DummyMod.json
```
{
  "Name": "Dummy Mod",
  "Version": "1.0",
  "Gameversion": "0.6.3.05 Fish Extract"
}
```
On the other hand if I want to define my mod as compatible with any game version beginning with "0.8.4.xx XXXXX XXXX", I define the first 5 characters of the version label "0.8.4". For compatibility beginning with "0.8.x.xx XXXXX XXXX" i define the first 3 characters "0.8". Basically in its current implementation the mod loader checks how many characters I have in my game version definition. If it is exactly 3 or exactly 5 characters then the loader will cut the current game version from the game assembly to the same amount of characters and compare the value as number with value of my definition. If the number is greater or same, the mod will be loaded.

DummyMod.json
```
{
  "Name": "Dummy Mod",
  "Version": "1.0",
  "Gameversion": "0.8.4"
}
```

If I define more then 5 characters, the loader will handle it as exact version definition and compare it to the whole label. Like in the first example. If I have 1, 2 or 4 characters, the loader will write in the log file that the format is unknown and will not load the mod.

# Mod Loader Version

This optional field is implemented to handle any backward compatibility issues in the future. Mods which are made for a more recent version of the WTFML and might not be compatible with the given version. To prevent possible crashes it will disable any mods which are defined for a greater WTFML version.

For example assuming the "0.2" WTFML version should be able to handle mods for WTFML version "0.3" which is injecting the loader earlier in the game loading process, to make more methods availble for patching. If "0.3" mods would be patching those methods, the "0.2" version would be unable to access them. In case somebody trys to load my Future Dummy Mod on the "0.2" mod loader, I can define it as only compatible with "0.3" and greater, to be disabled for any earlier version of mod loader (beginning with 0.2, as 0.1 has not implemented this function yet and will probably crash).

DummyMod.json
```
{
  "Name": "Future Dummy Mod",
  "Version": "1.0",
  "Loaderversion": "0.3"
}
```
