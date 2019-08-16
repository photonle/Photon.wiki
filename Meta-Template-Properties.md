# Meta Properties
The `.Meta` table defines and configures the behavior and appearance aspects of the lights that reference it.

```lua
meta_name = {
	AngleOffset = -90,
	W = 8.1,
	H = 7.5,
	Sprite = "sprites/emv/emv_whelen_src",
	Scale = 1.4
}
```

### Index/Name
Each sub-table within the `.Meta` table must have a unique index/name. Examples of indexes could include `front_primary`, `front_corner`, `rear_primary`, etc.

In the example above, `meta_name` is the index.

### `Meta.AngleOffset`
***
```lua
meta_name = {
	AngleOffset = -90
}
```
The angle offset _adds_ its value to the `yaw` angle of all its lights. This is generally used to set the yaw of front and rear-facing lights so each actual light can simply be set to `Angle(0, 0, 0)`.

A value of `AngleOffset = -90` will face the lights forward while `AngleOffset = 90` will face the lights backward (assuming each light is set to `Angle(0, 0, 0)`).

### `Meta.MultiEmit`

***

```lua
meta_name = {
	MultiEmit = {
		Vector(-1, 0, 0),
		Vector(0, 0, 0),
		Vector(1, 0, 0)
	}
}
```
**EXAMPLE** Renders a row of three lights, separated by 1 point.

On longer sprites, `MultiEmit` renders multiple lights operated as one. This generally offers a better appearance than `WMult` without the complexity of defining more individual lights.

### `Meta.W`

