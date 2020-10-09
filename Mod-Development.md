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
The mod metadata format is simply the ModMetadata class found in WTFModLoader/WTFModLoader/Manager/ModMetadata.cs serialized to JSON. There are four main fields:

string Name
string Description
string Version
List<ModMetadata> Dependencies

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
  ]
}
```

Default Mod Metadata
If the mod loader cannot find or cannot load an appropriate metadata file for a mod, then it will create a fake, default, metadata. This is done by using the mod class's fully qualified type name for the Name field and the version "0.0" for the Version field.

No other fields are defaulted.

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

