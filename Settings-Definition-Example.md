Example settings
```csharp
    public class CustomSettings : SettingsBase<CustomSettings >
    {
        // Your mod name in human readable format, e.g. "Limited Mercenary Contract"
        public override string ModName => "Your Mod Name";
        // The name of the folder within which the settings will be saved, e.g. "Aragas.MercenaryContract"
        public override string ModuleFolderName => "Name_of_Folder_Used_for_Saving_Settings";

        // I recommend to use format "INTERNALMODNAME_v1", e.g. "Aragas.MercenaryContract_v1"
        // You SHOULD change the version if you change the setting class in a non backwards-compatible way
        [XmlElement]
        public override string ID { get; set; } = "Aragas.MercenaryContract_v1";

        // Actual configuration definition
        [XmlElement]
        [SettingProperty("Enabled", "")]
        [SettingPropertyGroup("General")]
        public bool Enabled { get; set; } = true;

        [XmlElement]
        [SettingProperty("Apply Relationship Rules to NPC", "")]
        [SettingPropertyGroup("General")]
        public bool ApplyRelationshipRulesToNPC { get; set; } = false;

        [XmlElement]
        [SettingProperty("Independent Multiplier", 1, 4, "Relationship multiplier when Hero is independent.")]
        [SettingPropertyGroup("Multipliers")]
        public int IndependentMultiplier { get; set; } = 1;

        [XmlElement]
        [SettingProperty("Mercenary Multiplier", 1, 4, "Relationship multiplier when Hero is a mercenary.")]
        [SettingPropertyGroup("Multipliers")]
        public int MercenaryMultiplier { get; set; } = 1;

        [XmlElement]
        [SettingProperty("Vassal Multiplier", 1, 4, "Relationship multiplier when Hero is a vassal.")]
        [SettingPropertyGroup("Multipliers")]
        public int VassalMultiplier { get; set; } = 2;
    }
```