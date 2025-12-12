# MuditaTrebleSettings

Treble and Lineage Settings
Mudita OS Firmware 1.1.0 (1.1.1 Should work)
MisterZtr Lineage OS 23 GSI
2025-12-12 2pm CST

These are just settings that make the Kompakt behave how I like it.

Known critical (ROM will crash without them) settings will be marked with ++
Important (Lack of important functionality) will be marked +

    System Settings:
       ++ Notifications > Notification Light > Disabled
          Accessibility > Color and Motion > Remove animations
          In Developer Options, set all animations settings to 0
          System > Developer Options > Background process limit > At most 3 processes

    
    Treble Settings
        System Updates - Skip
        
      Mediatek Settings:
        Rotation perf > Disabled
        Mediatek GED KPI Support > Enabled
        Forward-port support for forceCognitive > Enabled
      
      Doze Settings:
        Enable Handwave gesture > Disabled
        Enable out-of-pocket gesture > Disabled
      
      Display Settings:
        Force Refresh rate > Don’t Force
        Dynamic Refresh rate > Enabled (Checking in Dev options framerate is stuck @ 60, unsure if this works)
        Disable SF GL backpressure > Enabled
        Disable SF HWC backpressure > Enabled
        Latch Unsigned Buffers > Disabled
        Auto Latch Unsigned > Enabled
        Disable Backpressure > Enabled
        Disable HW overlays > Disabled
        Force allow Always-On-Display > Enabled
        Render engine backend > Don’t Override
        Blur > Kawase
        Set alternative brightness curve > Disabled
        Set linear brightness curve > Disabled
        Force alternative backlight scale > Disabled
        Disable backlight of hardware buttons > Disabled
        Allow setting brightness to the lowest possible > Disabled
      
      User Interface:
        Two-Pane Layout > Disabled
        Force navigation bar disabled > Enabled
        Pointer Type > Mouse Cursor
        FOD Icon Color > Green
        Set status bar top padding > -1
        Set status bar start padding > 0
        Set status bar end padding > 0
        Accent color > Default
        Icon shape > Default
        Icon Pack > Default
        Font Family > Default
      
      Audio Settings:
        Use alternative audio policy > Disabled
        Use alternative way to detect headsets > Disabled
        Disable audio effects > Disabled
        Disable fast audio > Disabled
      + Disable Voice Call in route > Enabled
        Use System Wide BT HAL > Enabled
        Set maximum connected bluetooth audio devices > 1
        Set eSCO transport unit size > 0 (Default)
        Disable LER APCF Extended feature > Disabled
        Cap LE vendor version > Default
        Predefined workarounds > Mediatek
        Set unsupported Bluetooth commands > 182
        Set unsupported Bluetooth og features > Default
        Set unsupported Bluetooth LE features > Default
        Set unsupported Bluetooth states > Default
      
      Audio effects:
        All Disabled
      
      Telephony Settings:
        SIM Count > Default
        Signal meter method > Default
        Automatically restart RIL > Disabled
        Patch SMSC > Enabled
        Force display 5g network > Disabled
        Restricted networking mode > Disabled
      
      IMS Settings:
      	I did not create an IMS APN
      + I DID install IMS APK for Mediatek R+ vendor
        Request IMS Network > Disabled
      + Force presence of 4G Calling setting > Enabled
        Allow binder thread on incoming calls > Disabled
      
      Camera Settings:
      All disabled / No Override
      
      Misc. Settings:
        Set BIOMETRIC_STRONG security level > Disabled
        Enable Securize > Enabled
        Treat virtual sensors as real > Disabled
        Set Launcher3 as recents provider > Disabled
        Disable WPA3/SAE > Disabled
        Disable FUSE Storage layer > Disabled
        Activity Anim Perf Override > Disabled
        LMK Tweaks > Enabled
        Disable EXPENSIVE_RENDERING power mode > Disabled
        Enable Agold/Unihertz DT2W > Disabled
        Force disable display Doze Suspend state to allow AoD on some devices > Disabled
        Double tap to wake > Disabled
