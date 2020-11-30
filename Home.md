# Final Game
Names Here
***
This page acts as a weekly brief for the most pressing tasks for this project. 
Pinterest for visuals: https://www.pinterest.com/brydony/final-project-board/

***
Week 1 Tasks
Art
* Scale
* Character Sprite: 2 sprites, one for upper body one for lower body
* Weapon Sprites: 2 weapons pistol and galeforce, galeforce sprite should be circular
* Bullet & Ammo Sprites: Matching ammo for the weapons.


***
Coding
* Rotating body: Top half points towards mouse while bottom half points toward the walking direction. Half circle rotation from the front. 
* Ammo for weapons: Should gather ammo on a collision
* Throwable weapon: Press G to throw a weapon. The thrown weapon should be affected by gravity and other rigid bodies but should travel indefinitely until it hits something. Thrown weapons should not despawn. 
* Camera follow: The camera follows the player for now
* Reorganize Main Scene:
* Fixing mouse cursor.
* Fix Enemy Pathing: Enemies are currently moving to the wrong grid spot using the A* pathfinding. The reason seems to be based upon the start location of the grid and the player. 

***
Week 4
taiyo create tiles for tile map system/tiles for rounded corners
taiyo check enemy error - null object?
taiyo look at animator for weapon animations
brydon character animation - more noticeable animation; dimensions 1866x152
cassie window double paned and walls; or taiyo make all tiles so cohesive with tile map?
masaya/taiyo walking vs weapon animation timing
enemy spawn - ienumerator 
masaya sliding door that creates a more scenic experience - breaking into separate scenes
expand space and make player resolution for weapon smaller
shearblade code? raycast? 

greg's feedback
bullet emerges from gun, rather than human
feels good
enemy's movement is creeping towards player
spaces are really tight; bigger arena maybe? depending on our bandwidth for levels 2 and 3
health bar doesn't work yet
no lab this week so we need to communicate over thanksgiving break among ourselves

***
GRIND WEEK
* dialogue system - ask greg if we really need it
* 2nd and 3rd level
* shearblade isn't implemented - do we need it?
* character galeforce animation; brydon boss enemy sprites (can be similar to the 1st enemy)
* window? combination of object; interior windows? animation for broken window and sfx - in 2nd and 3rd level
* scene splitting - levels as multiple scenes to rework how the levels flow; technical issue vs actual clone of hotline miami - ask greg
as long as 3 states of the game, stages can be continuous
* use both shearblade and gun in first level; decrease ammo
* spawner or have enemies in level already? hide spawning areas with sprites - masaya
* masaya level design send to taiyo and break up the scenes
* dead sprites - cassie and brydon
* animation for enemy ??? little bug - left to right movement. not sure how to fix - masaya or taiyo
* NAME??
* and space like fonts - maybe like courier

***
greg's feedback
* bullet goes through enemy 
* blood particle very smooth/high res compared to pixelated world. blood in pixelated form
* ~ nice taste ~ of the game
* not grading on how well to clone something; what is worth saving/cutting
* animation and juice is strength; mechanics are really good
* monsters and slow and chill
* good satisfaction in end state
* dialogue system - wasn't really thinking about one; upfront to have flavor and set tone; he'd be curious to see it; dialogue system probably shouldn't be where the door is; somehow if you have room to put it in, then okaaaaay
* really like the movement and how everything is moving in game; expressing itself clearly in its style; back it up in its gameplay substance

CONTENT - literally just having the rest of the levels; put in what is already working; all weapons, all enemies
* zone to zone and that's "three" levels
* extension of map, enemies, weapons, ammo, dialogue system (context in flavor, but not essential)

***
toby's feedback
* marking how to switch weapons in game in UI; making shearblade 1 (weapons in order of when they appear)
* maybe shearblade ISN'T as useful and that's the point. should've used ammo better - intentionally bad; on theme; keep it basically

***
OKAY THINGS TO DO
* persistent scenes - perfect
* useless knife - perfect; swiping animation works - player can't be hurt and deals damage to enemy
* weapon UI in order with 1,2,3,4
* pixelated blood - 3d sphere --> 2d rectangle; purple for enemy and red for human
* delete bullet after enemy collision
* windows
* fog of war; enemies coming out of the shadows
* dialogue system - background premise at beginning of game
* win/end screen
* keep ammo and weapons from each scene
* maybe player can always have shearblade or always have it at beginning of level

scenes that have transitions - take from 1st level so we don't do it from scratch
* Level 1 - 1 scene
* Level 2 - 2-3 scenes
* Level 3 - 3 scenes with boss enemy and spawn 1st level enemies
