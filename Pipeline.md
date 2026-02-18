**Concept Art**
Vraag tijdens het maken van concept art altijd om zo veel mogelijk feedback van je teamgenoten en zo mogelijk ook van de klant. bedenk voordat je begint altijd eerst hoeveel iteraties je gaat maken en hoeveel tijd je hieraan wilt spenderen.

De volgende hiërarchie word gebruikt voor het bepalen van final designs:
De klant > Meerderheid van de stemmen binnen het team > Lead Artist

Zorg bij het maken van reference sheets dat de modeller alle relevante aanzichten heeft.

**Done Assets**
"Done Assets" zijn assets die aan alle nodige eisen voldoen om in de game te komen, Done Assets hoeven niet perse de laatste iteraties van een asset te zijn.

Done assets moeten minstens aan de volgende eisen voldoen:

*Models*
- geen n-gons
- geen inverted faces(tenzij expliciet nodig)
- Zo min mogelijk tris
- scale, rotation en origin kloppen
- overzichtelijke en compacte uv's
File format
- .obj
- .fbx als de mesh een rig, animaties en/of meerdere uv maps heeft

*Textures and Sprites*
- Standaard texture formaat is 512x512, als een hogere resolutie nodig is gebruik 1024 of 2048.

*Animaties*
- De animaties werken in de engine
- er is een system in plaats om de animaties af te spelen

**Programmas**
Modelling and sculpting: Blender
Concept art and sprites: Adobe Photoshop, Clip Studio Paint
Textures and baking: Adobe Subdtance 3d Paint, Adobe Photoshop, Clip Studio Paint
Animatie: Blender, Engine, TVPaint
Engine: Unity

**Folders en naamgeving**
*Assets> / Test>Person>*
Textures>...>T_Name_000
Textures>Sprites>...>T_name_000
Meshes>...>M_Name_000
Materials>...>Mat_Name_000
ShaderGraphs>...>SG_Name_000
Animations>...>A_Name_000
Animations>AnimationControllers>...>AC_name_000
VFX>ParticleSystems>...>PS_Name_000
Prefabs>...>PF_name_000
Scenes>...>NameScene_000
Test>Person>PersonTestScene_000

Deze folder structuur word binnen de assets folder en ook binnen iedereens test folder gebruikt.

**Assets implimenteren of testen**
Werk tijdens het implimenteren of testen van assets altijd op je eigen feature branch, bijvoorbeeld: "Dylan-CharacterModel".

Zorg ook dat je in je eigen scene(s) werkt. Wanneer je iets in een andere scene moet implimenteren, Zorg dan dat de persoon die voor het laatste in deze scene heeft gewerkt hiervan op de hoogte is en dat jou branch helemaal up to date is met de laatste veranderingen die aan deze scene zijn gemaakt.

Stop test en work in progress assets in je eigen test folders en "Done Assets" in de des betreffende art folder buiten de test map.

Zet in de beschrijving van je commits in welke folders de assets die je gepushed hebt te vinden zijn, bijvoorbeeld:
"Meshes>Characters
Test>Dylan>Animations>Character"