Babies and Children has support for Alien Race children. Not all races might work well.

More customization for Alien Race children will be added over time.


## AlienChildDef
Adding customization/tweaking for an alien race is done over `AlienChildDefs`. Current possible tweaking:
* `babyGraphic` Custom baby graphic texture path.
* `toddlerGraphic` Custom toddler graphic texture path (multi graphic)
* `childHeadGraphic` Custom child head graphic texture path (multi graphic).
* `childHeadOffset` Head offset to make head go up or down on the body if its not how you want. Numbers 0.1-1 (0.5 etc.) will make head go down. 1-* will make head go up on the body.
* `childBodyGraphic` Custom child body graphic texture path (multi graphic).
* `scaleChild` Scale child or not.
* `scaleTeen` Scale teenager or not.
* `cryingSound` Custom baby crying sound def.

## Custom Baby/Toddler graphics
You can have custom looking babies and toddlers for your alien children. 
Babies are Single graphic where as toddlers (as they can walk) are multi graphic. Which means for toddlers you will need two more textures for them.
There is an example below from [Cutebold Race](https://steamcommunity.com/sharedfiles/filedetails/?id=2147295726): 

![Baby](https://i.imgur.com/LxlXG28.png)
![Toddler south](https://i.imgur.com/aAjFj2J.png)
![Toddler east](https://i.imgur.com/lzjjz5f.png)
![Toddler north](https://i.imgur.com/Wd7sIn4.png)

Add the textures you made to the textures folder and make an `AlienChildDef`
```xml
<!-- Cutebold.xml example AlienChildDef -->
<?xml version="1.0" encoding="utf-8"?>
<Defs>
	<BabiesAndChildren.AlienChildDef>
		<defName>Alien_Cutebold</defName> <!-- defName of the alien race -->
		<babyGraphic>Cutebold/Bodies/Simple/Naked_Cutebold_Newborn_south</babyGraphic> <!-- Texture path to baby texture -->
		<toddlerGraphic>Cutebold/Bodies/Simple/Naked_Cutebold_Toddler</toddlerGraphic> <!-- Texture path to toddler texture -->
	</BabiesAndChildren.AlienChildDef>
</Defs>
```

## Custom child graphics
You can have custom graphics for your child age stage alien. You can have a custom head texture or a body texture, both is also possible.
You can use `childHeadOffset` to prevent head graphic being in the middle of the body etc.
Also added `scaleChild` and `scaleTeen` if you prefer them not to scale (otherwise a custom toddler texture might look bigger than a custom child texture because of the age-size scaling of a child).

```xml
<!-- Kobold.xml example AlienChildDef -->
<?xml version="1.0" encoding="utf-8"?>
<Defs>
	<BabiesAndChildren.AlienChildDef>
		<defName>Alien_Kobold</defName> <!-- defName of the alien race -->
		<babyGraphic>Hatchling/Naked_Kobold_Newborn_South</babyGraphic> <!-- Texture path to baby texture -->
		<toddlerGraphic>Hatchling/Naked_Kobold_Toddler</toddlerGraphic> <!-- Texture path to toddler texture -->
		<childHeadGraphic>Hatchling/For Later/Male_Child</childHeadGraphic> <!-- Texture path to child head texture -->
		<childHeadOffset>2.5</childHeadOffset> <!-- Head offset default: 1 -->
		<childBodyGraphic>Hatchling/For Later/Naked_Boy</childBodyGraphic> <!-- Texture path to child body texture -->
		<scaleChild>false</scaleChild> <!-- Scale child age stage default: true -->
	</BabiesAndChildren.AlienChildDef>
</Defs>
```

## Custom crying sound
You can also have a custom crying sound for your alien races. Sound files might need to have .ogg extension, but I am not sure about that. Example below has only one crying sound clip but you can have more. Humans have 3 different crying sound. [Human Sound Def](https://github.com/canefe/BabiesAndChildren/blob/main/Defs/SoundDefs/Pawn_Baby.xml)
```xml
<!-- Example RimHivers.xml -->
<?xml version="1.0" encoding="utf-8"?>
<Defs>
	<BabiesAndChildren.AlienChildDef>
		<defName>Hiver_Soldier</defName>
		<cryingSound>RimHivers_BabyCry</cryingSound>
	</BabiesAndChildren.AlienChildDef>

	<BabiesAndChildren.AlienChildDef>
		<defName>Hiver_Queen</defName>
		<cryingSound>RimHivers_BabyCry</cryingSound>
	</BabiesAndChildren.AlienChildDef>

	<BabiesAndChildren.AlienChildDef>
		<defName>Hiver_Worker</defName>
		<cryingSound>RimHivers_BabyCry</cryingSound>
	</BabiesAndChildren.AlienChildDef>

	<BabiesAndChildren.AlienChildDef>
		<defName>Hiver_Prince</defName>
		<cryingSound>RimHivers_BabyCry</cryingSound>
	</BabiesAndChildren.AlienChildDef>

  <SoundDef>
    <defName>RimHivers_BabyCry</defName>  <!-- defName to our SoundDef. This is what we put to cryingSound above -->
    <eventNames />
    <context>MapOnly</context>
    <subSounds>
      <li>
        <grains>
          <li Class="AudioGrain_Clip">
            <clipPath>RimHivers/insectcry</clipPath> <!-- Path to sound. You can have multiple sounds like how it works on humans.  -->
          </li>
        </grains>
      	<sustainLoop>False</sustainLoop>      	
        <volumeRange>
          <min>15</min>        
          <max>20</max>
        </volumeRange>      
        <pitchRange>
          <min>0.9</min>
          <max>1.2</max>
        </pitchRange>      
        <distRange>
          <min>0</min>        
          <max>50</max>
        </distRange>
      </li>
    </subSounds>
  </SoundDef>
</Defs>
```