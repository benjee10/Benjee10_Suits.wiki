## How to use Custom IVA Suits
The plugin also allows you to define custom IVA suits for use with the Stock Suit switcher introduced in 1.10. For that simply add the `IVA` node to your `SUITCOMBO` node containing the path to both the suit texture and normal map.

Example configuration ([EMU Suit](https://github.com/benjee10/Benjee10_Suits/blob/master/GameData/Benjee10_Suits/Shuttle/Suits.cfg#L3-L19))

```SUITCOMBO
{
        displayName = EMU (A)
        suitType = Default
        gender = Male
        name = benjee10_EMU_A_M
        suitTexture = Benjee10_Suits/Shuttle/EMU/Textures/EMU_diffA
	normalTexture = Benjee10_Suits/Shuttle/EMU/Textures/EMU_nrm
        sprite = Benjee10_Suits/Shuttle/EMU/Icons/EMU_A_M
        primaryColor = #ebebeb
        secondaryColor = #ebebeb
	IVA
	{
		suitTexture = Benjee10_Suits/Shuttle/ACES/Textures/ACES_diff
		normalTexture = Benjee10_Suits/Shuttle/ACES/Textures/ACES_nrm
	}
}
```
Key   |   Description
---|---
suitTexture|Relative GameData path to the suit texture
normalTexture|Relative GameData path to the normal map