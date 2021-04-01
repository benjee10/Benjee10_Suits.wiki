## How to use `ModuleWearableProp`
ModuleWearableProp allows you to attach a part to any bone of the kerbal.

Example module configuration ([EMU Headpiece](https://github.com/benjee10/Benjee10_Suits/blob/master/GameData/Benjee10_Suits/Parts/EMU_headpiece.cfg))
```
MODULE
{
	name = ModuleWearableProp
	moduleId = EMUlight
	propType = HELMETPROP
	attachTransform = helmet
	positionOffset = -0.015,0.1,0
	rotationOffset = 82,-90,0
	HEADLIGHT
	{
		lightName = light
                lightName = ...
	}
}
```
Key & Nodes   |   Description
---|---
propType|Type of the prop - See Prop Type table below
attachTransform|Name of the bone used to attach the prop
positionOffset|Relative position of the prop to the attached bone
rotationOffset|Relative position of the prop to the attached bone
disableHelmet|If set to true, the stock helmet will be removed when equipped
visorAnimationName|Attach animation to visor raise/lower event
HEADLIGHT	|Can contain multiple lightName keys for mapping lights to the kerbal

### Prop Types
Prop Type   |   Description
---|---
HELMET|For props that replace a helmet
HELMETPROP|For props that sit on top of the helmet
PROP|For props that don't replace or sit on top a helmet