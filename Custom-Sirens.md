Custom siren support was officially added in Version 71. All other methods done prior will not have desired results.

## Why was it changed? 
Photon previously relied on a large public table with numeric keys to store and access all sirens. Adding a custom siren previously involved copying the table and recreating within an addon, then adding the desired keys within. However, the copied table would frequently overwrite the Photon table when Photon updated, causing some users to lack updated sirens.

## Adding a Custom Siren 
### Sound Files 
First of all, you should have your siren files ready. There are important requirements that you need to consider.
* Your sound files have to be supported by the game. To check if your files are supported, check [the list of supported sound formats](https://gmod-games.thouvest.ovh/documents/sound_supported_formats.htm). (If the website is down try using the [WaybackMachine](http://web.archive.org/web/20170808001918/https://gmod-games.thouvest.ovh/documents/sound_supported_formats.htm)).
* Your sound files should contain loop points. There are free tools in the internet like [Wavosaur](https://www.wavosaur.com/) which will let you create them.
If you have considered all this, then you can proceed with the next step.

Next, navigate to your addons folder and create a new folder for your addon. Inside this folder you create a folder named `sound`. The rest of the structure inside this folder is up to you, but you may want to follow a specific naming rule. Most sirens are saved in `addons/my_custom_siren/sound/emv/sirens/`. Inside this folder, create a folder named like your siren. Now put your sound files inside this folder.

**Note:** Your path should be unique. If somebody else is using the exact same path your or the other addon will be overwritten. To prevent this, put a unique identifier in the folder name. For example: `addons/my_custom_siren/sound/emv/sirens/author_sirenname`.

If you have your files ready, you can proceed with the lua files.

### Lua Code 
Go back inside the folder of your addon (`addons/my_custom_siren/`). Now create new folders so you get this path: `addons/my_custom_siren/lua/autorun/photon/library/sirens/`. Inside the sirens folder, create a new lua file. The name of this file must not contain any spaces or any special characters (`_` and some other characters are allowed). Keep in mind that, like with the sound files, your name should be unique to prevent possible conflicts with other addons. An example for a good file naming is: `addons/my_custom_siren/lua/autorun/photon/library/sirens/author_sirenname.lua`.

Open the file with a text editor of your choice. You first want to check if photon is loaded or not. You can do that by putting `if not EMVU then return end` at the top of your file.

Every file inside `library/sirens/` is picked up automatically. On startup, Photon compiles and runs each file in that folder for you (on both the client and server) — there is no separate registration hook to call and no specific point in the loading order you need to wait for. Just call `EMVU.AddCustomSiren` at the top level of your file, as shown below.

### `EMVU.AddCustomSiren(identifier, data)`
This is the function you use to register your siren.

* `identifier` (string) — A unique string identifier for your siren. **This must not be a number** (or a string containing only a number) — numeric identifiers are reserved for Photon's own built-in sirens and will cause an error. See [Troubleshooting](#troubleshooting) below.
* `data` (table) — A table describing your siren. See the field reference below.

Photon does **not** rename or namespace your identifier for you, so make sure it's unique (e.g. prefix it with your name or addon name, like `"author_sirenname"`).

#### `data` fields
| Field | Type | Required | Description |
|---|---|---|---|
| `Name` | string | **Yes** | Name of the siren set, shown in the context menu and in the HUD. |
| `Category` | string | **Yes** | Category the siren is grouped under in the context menu. |
| `Set` | table (array) | **Yes** | The list of siren tones (WAIL, YELP, etc), must be a non-empty array. See below. |
| `Horn` | string | No | Path to the horn sound file, relative to the `sound/` folder. Defaults to SNDLVL `85` if `Volume` is omitted (see `Volume` below). |
| `Manual` | string | No | Path to a "manual" tone sound file, relative to the `sound/` folder. |
| `Volume` | number | No | Sound level of the siren. **This is not a 0–100 loudness/percentage value** — it's a Source engine sound level, using the same scale as the [`SNDLVL_` enums](https://wiki.facepunch.com/gmod/Enums/SNDLVL) (roughly 20–180, e.g. `SNDLVL_NORM` is 75). If omitted, siren tones and the manual tone default to SNDLVL `90`, but the horn defaults to SNDLVL `85` instead — setting `Volume` applies the same value to all of them. |

Each entry of `Set` is itself a table with the following fields:

| Field | Type | Required | Description |
|---|---|---|---|
| `Name` | string | **Yes** | Short name shown in the HUD (e.g. `"WAIL"`). |
| `Sound` | string | **Yes** | Path to the sound file for this tone, relative to the `sound/` folder. |
| `Icon` | string | No | Name of the icon shown in the HUD for this tone, from the built-in list below. Defaults to `"wail"` if omitted. |

You do **not** set an `ID` field yourself — Photon assigns it internally from the `identifier` you pass to `AddCustomSiren`.

#### Icons
`Icon` accepts one of Photon's built-in icon names:
`blackout`, `takedown`, `alley`, `alley-left`, `alley-right`, `lamp`, `horn`, `manual`, `phaser`, `hilo`, `yelp`, `wail`.

Using a name that isn't in this list (and hasn't been registered as a custom icon) won't cause an error — it will just render as a missing/blank icon in the HUD. If you need your own icon, you can register one client-side with `Photon.AddCustomHUDIcon(name, data)` before referencing it in `Set`; `name` must not collide with one of the built-in names above, or `AddCustomHUDIcon` itself will error.

### Full Example
```lua
if not EMVU then return end

EMVU.AddCustomSiren("author_sirenname", {
	Name = "My Custom Siren", -- Name visible in the context menu and in the HUD
	Category = "My Name", -- Category in the context menu
	Set = {
		{
			Name = "WAIL", -- Name visible in the HUD
			Sound = "emv/sirens/author_sirenname/wail.wav", -- Path to sound file (relative to the sound folder)
			Icon = "wail" -- Icon visible in the HUD
		},
		{
			Name = "YELP",
			Sound = "emv/sirens/author_sirenname/yelp.wav",
			Icon = "yelp"
		},
		{
			Name = "PHSR",
			Sound = "emv/sirens/author_sirenname/phaser.wav",
			Icon = "phaser"
		}
	},
	Horn = "emv/sirens/author_sirenname/horn.wav", -- (Optional) Path to the horn sound file
	Manual = "emv/sirens/author_sirenname/manual.wav", -- (Optional) Path to the manual tone sound file
	Volume = 75 -- (Optional) Sound level (SNDLVL, not a 0-100 loudness); applies to Set, Horn and Manual alike
})
```

### Testing your siren
Save the file and start your game. If everything worked and you didn't get any Lua errors, your siren will show up under its `Category`/`Name` in the Photon context menu (opened with your Photon keybind) and in the vehicle's siren HUD. If it doesn't appear, check the console for the error messages listed in [Troubleshooting](#troubleshooting) below.

To actually spawn a car using your custom siren, set `EMV.Siren` to the same string identifier you passed to `AddCustomSiren` in your vehicle's EMV file — in this example:
```lua
EMV.Siren = "author_sirenname"
```
See [EMV Vehicle Properties](Emergency-Vehicle-Properties) for more on `EMV.Siren` and `EMV.AuxiliarySiren`.

### Troubleshooting
`AddCustomSiren` checks your siren before registering it, so most mistakes are reported to console rather than failing silently — but not everything is checked. Find your symptom below:

| Symptom | Cause | Fix |
|---|---|---|
| Console error: `Custom sirens need a non-number identifier.` | `identifier` is a number, or a string containing only digits (e.g. `"5"`) — reserved for Photon's built-in sirens. | Use a descriptive string identifier. |
| Console error: `... uses an identifier that's already in use and has been skipped.` | Another siren (yours or another addon's) already registered with that exact `identifier`. Whichever siren loads first "wins"; every later one with the same identifier is skipped. | Pick a unique identifier, e.g. prefix it with your name or addon. |
| Console error: `... has an invalid format and has been skipped.`, followed by a reason like `missing required field 'Category'` or `Set[2] is missing required field 'Sound'` | Your `data` table is missing a required field, or an optional field (`Horn`, `Manual`, `Volume`) is the wrong type. | Check the [`data` fields](#data-fields) table above — `Name`, `Category`, and a non-empty `Set` (each with `Name` and `Sound`) are required. |
| Console error: `Siren '...' failed to compile and has been skipped...` or `... failed to load and has been skipped...` | Your siren `.lua` file has a syntax error, or throws a Lua error when run. Photon skips just that file rather than stopping the whole addon from loading. | Fix the reported error in your siren file. |
| Siren registers with no errors, but the sound never plays | `Sound`, `Horn`, or `Manual` point to a file that doesn't exist. These paths are only checked for being non-empty strings — not that the file actually exists at that location. | Double check the path is correct and relative to your addon's `sound/` folder. |
| Icon shows as blank/missing in the HUD | `Icon` doesn't match a built-in icon name (or a custom one you registered). This isn't validated, so it won't error. | Use one of the [built-in icon names](#icons), or register a custom one first with `Photon.AddCustomHUDIcon`. |
| Old addon prints a deprecation warning ~35 seconds after load, e.g. `Sound file not found for ...` | The addon is pushing sirens directly into the legacy `EMVU.Sirens` table instead of calling `EMVU.AddCustomSiren`. This path predates validation entirely and shouldn't be used. | Update the addon (or your own code) to call `EMVU.AddCustomSiren` instead. |
