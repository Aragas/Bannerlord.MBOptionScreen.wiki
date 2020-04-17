Example settings
```csharp
    public class CustomSettings : AttributeSettings<CustomSettings>
    {        
        // I recommend to use format "INTERNALMODNAME_v1", e.g. "Aragas.MercenaryContract_v1"
        // You SHOULD change the version if you change the setting class in a non backwards-compatible way
        public override string Id { get; set; } = "Aragas.MercenaryContract_v1";
        // Your mod name in human readable format, e.g. "Limited Mercenary Contract"
        public override string ModName => "Your Mod Name";
        // The name of the folder within which the settings will be saved, e.g. "Aragas.MercenaryContract"
        public override string ModuleFolderName => "Name_of_Folder_Used_for_Saving_Settings";

        // Actual configuration definition
        [SettingProperty("Enabled", "")]
        [SettingPropertyGroup("General")]
        public bool Enabled { get; set; } = true;

        [SettingProperty("Apply Relationship Rules to NPC", "")]
        [SettingPropertyGroup("General")]
        public bool ApplyRelationshipRulesToNPC { get; set; } = false;

        [SettingProperty("Independent Multiplier", 1, 4, "Relationship multiplier when Hero is independent.")]
        [SettingPropertyGroup("Multipliers")]
        public int IndependentMultiplier { get; set; } = 1;

        [SettingProperty("Mercenary Multiplier", 1, 4, "Relationship multiplier when Hero is a mercenary.")]
        [SettingPropertyGroup("Multipliers")]
        public int MercenaryMultiplier { get; set; } = 1;

        [SettingProperty("Vassal Multiplier", 1, 4, "Relationship multiplier when Hero is a vassal.")]
        [SettingPropertyGroup("Multipliers")]
        public int VassalMultiplier { get; set; } = 2;
    }
```

## Attributes
Each property you wish to show should be marked with ``SettingProperty`` attribute.
You can additionaly enable grouping by adding  ``SettingPropertyGroup`` attribute. ``'/'`` is used as the default separator.  
Right now, the mod provides these types in the setting menu:
* Bool
* Int
* Float
* String

``SettingProperty``has multiple constructors, each designed for the specific value it represents.
#### Bool
```csharp
        [SettingProperty("Enable Crash Error Reporting", false, "When enabled, shows a message box showing the cause of a crash.")]
        [SettingPropertyGroup("Debugging")]
        public bool DebugMode { get; set; } = true;
```

#### Int
```csharp
        [SettingProperty("Test Property 3", 0, 10, true, "")]
        [SettingPropertyGroup("Debugging/Test Group/Test Group 3")]
        public int TestProperty3 { get; set; } = 2;
```

#### Float
```csharp
        [SettingProperty("Test Property 4", 0f, 0.5f, 0f, 100f, false, "")]
        [SettingPropertyGroup("Debugging/Test Group/Test Group 2")]
        public float TestProperty4 { get; set; } = 0.2f;
```

#### String
```csharp
        [SettingProperty("Test Property 6", true, "")]
        [SettingPropertyGroup("Debugging/Test Group/Test Group 3")]
        public string TestProperty6 { get; set; } = "";
```