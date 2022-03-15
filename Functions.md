![image](https://user-images.githubusercontent.com/83262692/158308379-b2614456-21b6-4a6d-b890-14cfb34985d0.png)
# PERCLEAN - v2.5
In this wiki, you'll be seeing documentation about Perclean's functions and effects.

## > FUNCTIONS
### EnableLowQuality()
A function where you can enable/toggle specific effects that Perclean has to offer.

```lua
local p = require(workspace.PercleanModule)

p.EnableLowQuality("lighting")
```

### DisableLowQuality
Pretty self-explanatory, you can disable effects that you've enabled.

```lua
local p = require(workspace.PercleanModule)

p.DisableLowQuality("lighting")
```

## > EFFECTS
### CastShadow
When enabled, disables all part instances' *(parts, unions, wedges...)* [CastShadow](https://developer.roblox.com/en-us/api-reference/property/BasePart/CastShadow) property.

```lua
local p = require(workspace.PercleanModule)

p.EnableLowQuality("castshadow")
```

## Lighting
When enabled, disables global shadow, lighting effects, environment diffuse and specular scale, and fog *(if there is no Atmosphere instance inside Lighting)*.

```lua
local p = require(workspace.PercleanModule)

p.EnableLowQuality("lighting")
```

## PartRendering
When enabled, disables reflectance, and other smoothing and rendering properties.

```lua
local p = require(workspace.PercleanModule)

p.EnableLowQuality("partrendering")
```

## RenderDistance
When enabled, adds a render distance system where all parts out of distance will be invisible and won't render.

```lua
local p = require(workspace.PercleanModule)
local whitelist = { --OPTIONAL
workspace.Part1,
workspace.Glass1
}

p.EnableLowQuality(
	"renderdistance", 
	40, -- DISTANCE
	whitelist -- WHITELIST (OPTIONAL)
)
```
