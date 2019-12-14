# Changelogs.
A list of changes for the updates not on the [releases page](https://github.com/photonle/Photon/releases), where we can find them.

## Update 35
Release Date: August 2015

### Fixes
* Rotating lights fixed to affect source point

### Performance
* Significantly reduced server-side and client scan load
* Substantially improved FPS performance with multiple cars
* Major reworking of render stack to enhance FPS
* Over 100% higher FPS than previous version in many scenarios

### Manual Siren
* Manual siren now changes to a higher priority tone when activated while the primary siren is paused

### Sirens
* Edited Smart Siren tones to sound smoother (yelp and priority, no more "tick" noise)
* Redid all Smart Siren Rumbler tones to sound significantly less distorted
* Code 3 Mastercom B
  * actual set used by the Alaska State Troopers and many other agencies
* Code 3 Z3 
  * Code 3's modern flagship siren amplifier

### Traffic / Aux Lights
* Define an `EL_Disconnect` table in your TA sequence and all applicable emergency lighting indexes will be "disconnected" from the warning sequence
  * Serves as an alternative to the component-override for more precise control

### HUD
* Brand new HUD
  * Icons and colors based on the actual Whelen CenCom control panel
  * Light-stage meters for Primary and Auxiliary lights
    * "Traffic" lighting is now called "Auxiliary" (see [Best Practices](Best Practices))
  * See progress of available options on all features (with max of five illumination options displayed)
  * Highly optimized to render in up to 95% less time than previous HUD

### Vehicles
* TDM Dodge Charger
  * Correct taillight/parking light
  * Fixed rear Talons erroring out in Code 3 lightmode
* TDM Crown Victoria
  * Improved taillights to appear more realistic
  * New lighting technique for front headlights and markers
* LW 2015 Dodge Charger
  * Added default vehicle lighting

### Appearance
* Modified source color calculations to make color clearer, primarily in brightly lit environments
* Modified flare (or "corona") rendering to look smoother

### Auto Components
* Added Auto-components
  * Lighting equipment comes with standard with Photon
    * [Whelen Liberty](./../Components#whelen-liberty-sx)
    * [Whelen Legacy](./../Components#whelen-legacy)
    * [Whelen Justice](./../Components#whelen-justice)
    * [Federal Signal Integrity](./../Components#federal-signal-integrity)
    * [Federal Signal Valor](./../Components#federal-signal-valor)
    * [Federal Signal Vision SLR](./../Components#federal-signal-vision-slr)
    * [Federal Signal Legend](./../Components#federal-signal-legend)
  * Light colors, positions and patterns are completely automatic
    * Lightbars must be manually assigned patterns (each includes a minimum of three light modes and applicable ones come with traffic advisory capabilities)
  * Define the auto-component, position, angle and scale, every other property is handled automatically

### Submaterial Lighting
* Photon's basic lighting now supports setting vehicle submaterials for each applicable state

### Siren Context Menu
* Added siren-changing context menu
  * Right-click while driving a vehicle in a Sandbox-derived gamemode
  * Sirens are categorized on manufacturer or country

### Settings Menu
* Configure any Photon key control in the Utilities menu
* Clients can now control:
  * If Photon emergency lighting should render
  * If Photon standard lighting should render
  * The opacity of the emergency vehicle panel hud
* Servers can control
  * Whether players can adjust their siren model
  * Whether players can adjust their vehicle's lighting preset

### Index-free skinning.
* Specify a texture to use as the vehicle skin that is not affected by the player's used skin indexes
  * This means Photon cars can be released with a skin file that will always work and will not rely on whether the player has conflicting skins for those indexes or not