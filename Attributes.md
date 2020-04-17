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