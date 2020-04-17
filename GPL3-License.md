While the GPL3 license is known to be 'viral', there exists a workaround for modders.  
The usage of ``Bannerlord.MBOptionScreen`` as a NuGet package will not introduce any GPL3.0 code or binaries directly into your project. This at least eleminates the licensing issues in GitHub.  
  
If talking about distributing you mods on platforms like nexus, there is another workaround. Nexus has the ability to link one mod to another as a 'direct' dependency. As long as you reference [Bannerlord.MBOptionScreen](https://www.nexusmods.com/mountandblade2bannerlord/mods/612) as such dependency, not integrating it direcly into your mod, you should not have any licensing issues there too.

