**Unit Related Functions**
1. HealthFunctions.py
   a. HealthValue(health)
      i. Accepts any number
      ii. Signifies how much health the unit should have
2. HitboxFunctions.py
   a. EntityHitboxSize(xRadius, yRadius)
      i. Accepts 2 numbers of any value, 8 being a single tile
      ii. Signifies the area in which other entities cannot enter on the unit
   b. EntityHitboxShape(shape)
      i. Accepts “circle” or “square”
      ii. Signifies the shape of the hitbox entities can’t enter
   c. BlockHitboxSize(xRadius, yRadius)
      i. Accepts 2 numbers of any value, 8 being a single tile
      ii. Signifies the area in which the unit cannot enter blocks at
      iii. Recommended to be the same as EntityHotboxSize()
   d. BlockHitboxShape(shape)
      i. Accepts “circle” or “square”
      ii. Signifies the shape of the hitbox that it can interact with blocks with
      iii. Recommended to be the same as EntityHitboxShape
   e. HitboxCenter(x, y)
      i. Accepts 2 numbers of any value, negative numbers being right and down, positive being left and up, works like coordinates
      ii. Signifies where the center of the hitbox should be
      iii. Recommended to be left at (0, 0)
3. MovementFunctions.py
   a. MovementFly()
      i. Allows units to fly over blocks, ignoring their hitboxes unless landed
   b. MovementBipedal()
      i. Allows for movement of 2 legged units
   c. LegDistanceFromCenter(x, y)
      i. Decides where to place legs relative to the hitbox center
      ii. Will place the legs correctly following a circle, including all legs
   d. MovementMultipedal()
      i. Allows the movement of creatures with more than 2 legs
   e. LegLength(upperDis, kneeDis, lowerDis)
      i. Used in tandem with MovementMultipedal() and MovementSlither()
      ii. Allows for the distinction of leg length at each main segment
      iii. A value of 16 is a single tile
   f. LegCount(legNum)
      i. Used in tandem with MovementMultipedal()
      ii. Takes any number from 3 to 8 corresponding to the number of legs wanted on a unit
   g. MovementSlither()
      i. Allows for a snake-like movement of units
      ii. Allows units to move in a straight line through any number of opposing or natural blocks
   h. UnitTargetType(type1, type2, type3)
      i. Accepts “opposing_core”, “opposing_units”, “opposing_blocks”, “neutral_blocks”, “alliance_core”, “alliance_units”, “alliance_blocks”
      ii. Used by non-player units to know what to target for the AI
4. TextureFunctions.py
   a. TextureName(name)
      i. Accepts any directory to find the texture for the body of the unit
      ii. Formatted as: “assets.units.<filename>.png
   b. BipedalLegTextureLeft(name)
      i. Accepts any directory to find the texture for the left leg of the unit
      ii. Formatted as: “assets.units.<filename>.png”
   c. BipedalLegTextureRight(name)
      i. Accepts any directory to find the texture for the right leg of the unit
      ii. Formatted as: “assets.units.<filename>.png”
   d. MultipedalUpperLegTexture(name)
      i. Accepts any directory to find the texture for the upper leg of the unit
      ii. Formatted as: “assets.units.<filename>.png”
   e. MultipedalKneeLegTexture(name)
      i. Accepts any directory to find the texture for the knee of the unit
      ii. Formatted as: “assets.units.<filename>.png”
   f. MultipedalLowerLegTexture(name)
      i. Accepts any directory to find the texture for the lower leg of the unit
      ii. Formatted as: “assets.units.<filename>.png”
   g. MultipedalFootLegTexture(name)
      i. Accepts any directory to find the texture for the foot of the unit
      ii. Formatted as: “assets.units.<filename>.png”
   h. FlyWingTextureLeft(name)
      i. Accepts any directory to find the texture for the left wing of the unit
      ii. Formatted as: “assets.units.<filename>.png”
   i. FlyWingTextureRight(name)
      i. Accepts any directory to find the texture for the right wing of the unit
      ii. Formatted as: “assets.units.<filename>.png”
   j. WeaponTextureName(name)
      i. Accepts any directory to find the texture for the weapon
      ii. Formatted as: “assets.units.weapons.<filename>.png”
5. WeaponFuntions.py
   a. WeaponCenter(x, y)
      i. Accepts 2 numbers of any value 
      ii. Moves the weapon relative to the center of the hitboxes
   b. BulletSpawnSide(side)
      i. Set which side is the front of the weapon
      ii. Accepts “front”, “left”, “back” and “right”
   c. WeaponRotateLimits(leftLimit, rightLimit)
      i. Accepts 2 numbers of any value from 0 to 360
      ii. Sets how far it can rotate in any directions
      iii. Will attempt to rotate the weapon so the BulletSpawnSide() is facing a WeaponTarget()
   d. WeaponRotatePoint(rotateX, rotateY)
      i. Sets where the weapon will rotate from relative to the center of the weapon
      ii. Accepts 2 numbers of any value
   e. WeaponTarget(type1, type2, type3)
      i. Accepts “opposing_core”, “opposing_units”, “opposing_blocks”, “neutral_blocks”, “alliance_core”, “alliance_units”, “alliance_blocks”
      ii. Sets what the weapon will attempt to face 
   f. WeaponAmmoType(ammo)
      i. Accepts “short_ranged”, “long_ranged”, “flame”, “repair”, “heal”
      ii. Sets what kind of bullet the weapon will spawn
   g. WeaponParent(name)
      i. Accepts “body”, “left_wing”, “right_wing”, “slither_tail_1”, “slither_tail_2”, “slither_tail_3”, “multipedal_upper_leg”, “multipedal_knee” and “multipedal_lower_leg”
      ii. Dictates where the weapon is mounted and changed it to be mounted relative to the mounting spot

**Unit File Types:**
1. Player.py
   i. Where the data is stored for all Unit Functions for the Player Unit
2. Units.py
   i. Where the data is stored for all Unit Functions for the Autonomous Units
3. Weapons.py
   i. Where the data is stored for all Unit Functions for the Weapons on each Unit

**Creating Units**
1. For all units:
   a. Open the Units.py file in your prefered text editor(microsoft notepad will work)
   b. On a new line, no indents write “class”
   c. Next to “class”, separated by a space, put the name of your unit and a colon
   d. Press ENTER, this will automatically indent the code
   e. Type “Health.HealthValue()”, put the health of the unit in the parenthesis, make sure its a numerical value, not a word
   f. On a new line type “Hitbox.EntityHitboxSize()” put two numbers in the parenthesis separated by a “, “. this is the horizontal and vertical radius of the entity hitbox
   g. Under that type “Hitbox.EntityHitboxShape()” and put either “circle” or “square” in it, make sure to have quotes around it, this dictates what 
   h. shape the hitbox will be 
   i. Once you have that type “Hitbox.BlockHitboxSize()” and put in two values for the horizontal and vertical radius, separated by a “, “. this will dictate the size of the hitbox that allows for it to hit blocks. I recommend making it the same as or close to what you made “Hitbox.EntityHitboxSize”
   j. Under that type “Hitbox.BlockHitboxShape()” with either “circle” or “square” in it(remember the quotes). This will dictate the shape of the block interaction hitbox. I recommend making it the same shape as “Hitbox.EntityHitboxShape()”
   k. For the last line for all units, type “Hitbox.HitboxCenter()” and put two numbers in the parenthesis, separated by a “, “. this will tell it where to have the entities hitbox be relative to the center of a tile. I recommend leaving as “0, 0”
   l. Then decide what movement this unit will use
2. If your unit is going to fly, follow these steps:
   a. Type “Movement.MovementFly()” this will tell it that this is a flying unit
   b. Next, type “Movement.LegDistanceFromCenter()” and input two numbers, this tells it where to place the wings relative to the hitbox center
   c. After that, type “Movement.UnitTargetType()” and input three of the options listed for it above, leave the quotes there and put a “, “ between each one. This will tell the unit what things in the game to favor, if none of the targets exist, it will sit where it is until a target exists.
   d. Once you have those, type “Textures.TextureName()” and put in the directory and file name of the texture for its main body in quotes. This tells the game what the unit should look like
   e. On the next line, type “Textures.FlyingWingTextureLeft()” and put the directory and file name for the left wing in quotes.
   f. After that, type “Textures.FlyingWingTextureRight()” and put the directory and file name for the right wing in quotes
   g. Once that’s done, type “Weapons.” and the name of the weapon you want this unit to have
3. If your unit is going to walk on two legs, follow these steps:
   a. Type “Movement.MovementBipedal()”. This will tell it that this is a bipedal unit
   b. Then type “Movement.LegDistanceFromCenter()” and input two numbers, this tells it where to place the legs relative to the hitbox center
   c. After that, type “Movement.UnitTargetType()” and input three of the options listed for it above, leave the quotes there and put a “, “ between each one. This will tell the unit what things in the game to favor, if none of the targets exist, it will sit where it is until a target exists.
   d. Once you have those, type “Textures.TextureName()” and put in the directory and file name of the texture for its main body in quotes. This tells the game what the unit should look like
   e. On the next line, type “Textures.BipedalLegTextureLeft()” and put the directory and file name for the left leg in quotes.
   f. After that, type “Textures.BipedalLegTextureRight()” and put the directory and file name for the right leg in quotes
   g. Once that’s done, type “Weapons.” and the name of the weapon you want this unit to have, repeat this step for multiple weapons
4. If your unit is going to walk on more than two legs, follow these steps:
   a. Type “Movement.MovementMultipedal()”. This will tell it that this is a multipedal unit
   b. Then type “Movement.LegDistanceFromCenter()” and input two numbers, this tells it where to place the legs relative to the hitbox center
   c. After that, type “Movement.UnitTargetType()” and input three of the options listed for it above, leave the quotes there and put a “, “ between each one. This will tell the unit what things in the game to favor, if none of the targets exist, it will sit where it is until a target exists.
   d. Once you have those, type “Textures.TextureName()” and put in the directory and file name of the texture for its main body in quotes. This tells the game what the unit should look like
   e. On the next line, type “Textures.MultipedalUpperLegTexture()” and put the directory and file name for the upper leg in quotes.
   f. After that, type “Textures.MultipedalKneeLegTexture()” and put the directory and file name for the knee in quotes
   g. After that, type “Textures.MultipedalLowerLegTexture()” and put the directory and file name for the lower leg in quotes
   h. After that, type “Textures.MultipedalFootLegTexture()” and put the directory and file name for the foot in quotes
   j. Once that’s done, type “Weapons.” and the name of the weapon you want this unit to have, repeat this step for multiple weapons
5. If your unit is going to move like a snake, follow these steps:
   a. Type “Movement.MovementMultipedal()”. This will tell it that this is a multipedal unit
   b. After that, type “Movement.UnitTargetType()” and input three of the options listed for it above, leave the quotes there and put a “, “ between each one. This will tell the unit what things in the game to favor, if none of the targets exist, it will sit where it is until a target exists.
   c. Once you have those, type “Textures.TextureName()” and put in the directory and file name of the texture for its main body in quotes. This tells the game what the unit should look like
   d. On the next line, type “Textures.MultipedalUpperLegTexture()” and put the directory and file name for the upper leg in quotes(leave this blank if it doesn’t have a asset for this or doesn’t use it)
   e. After that, type “Textures.MultipedalKneeLegTexture()” and put the directory and file name for the knee in quotes(leave this blank if it doesn’t have a asset for this or doesn’t use it)
   f. After that, type “Textures.MultipedalLowerLegTexture()” and put the directory and file name for the lower leg in quotes(leave this blank if it doesn’t have a asset for this or doesn’t use it)
   g. After that, type “Textures.MultipedalFootLegTexture()” and put the directory and file name for the foot in quotes(leave this blank if it doesn’t have a asset for this or doesn’t use it)
   h. Once that’s done, type “Weapons.” and the name of the weapon you want this unit to have, repeat this step for multiple weapons

**Player Creation**
1. For all Player Unit Types:
   a. Open the Player.py file in your prefered text editor(microsoft notepad will work)
   b. On a new line, no indents write “class”
   c. Next to “class”, separated by a space, put the name of your unit and a colon
   d. Press ENTER, this will automatically indent the code
   e. Type “Health.HealthValue()”, put the health of the unit in the parenthesis, make sure its a numerical value, not a word
   f. On a new line type “Hitbox.EntityHitboxSize()” put two numbers in the parenthesis separated by a “, “. this is the horizontal and vertical radius of the entity hitbox
   g. Under that type “Hitbox.EntityHitboxShape()” and put either “circle” or “square” in it, make sure to have quotes around it, this dictates what shape the hitbox will be 
   h. Once you have that type “Hitbox.BlockHitboxSize()” and put in two values for the horizontal and vertical radius, separated by a “, “. this will dictate the size of the hitbox that allows for it to hit blocks. I recommend making it the same as or close to what you made “Hitbox.EntityHitboxSize”
   i. Under that type “Hitbox.BlockHitboxShape()” with either “circle” or “square” in it(remember the quotes). This will dictate the shape of the block interaction hitbox. I recommend making it the same shape as “Hitbox.EntityHitboxShape()”
   j. For the last line for all units, type “Hitbox.HitboxCenter()” and put two numbers in the parenthesis, separated by a “, “. this will tell it where to have the entities hitbox be relative to the center of a tile. I recommend leaving as “0, 0”
   k. Then decide what movement this unit will use
2. If your unit is going to fly, follow these steps:
   a. Type “Movement.MovementFly()” this will tell it that this is a flying unit
   b. Next, type “Movement.LegDistanceFromCenter()” and input two numbers, this tells it where to place the wings relative to the hitbox center
   c. After that, type “Movement.MovementPlayerControlled()” this tells it that the player controls this unit
   d. Once you have those, type “Textures.TextureName()” and put in the directory and file name of the texture for its main body in quotes. This 
   e. tells the game what the unit should look like
   f. On the next line, type “Textures.FlyingWingTextureLeft()” and put the directory and file name for the left wing in quotes.
   g. After that, type “Textures.FlyingWingTextureRight()” and put the directory and file name for the right wing in quotes
   h. Once that’s done, type “Weapons.” and the name of the weapon you want this unit to have
3. If your unit is going to walk on two legs, follow these steps:
   a. Type “Movement.MovementBipedal()”. This will tell it that this is a bipedal unit
   b. Then type “Movement.LegDistanceFromCenter()” and input two numbers, this tells it where to place the legs relative to the hitbox center   
   c. After that, type “Movement.MovementPlayerControlled()” this tells it that the player controls this unit
   d. Once you have those, type “Textures.TextureName()” and put in the directory and file name of the texture for its main body in quotes. This tells the game what the unit should look like
   e. On the next line, type “Textures.BipedalLegTextureLeft()” and put the directory and file name for the left leg in quotes.
   f. After that, type “Textures.BipedalLegTextureRight()” and put the directory and file name for the right leg in quotes
   g. Once that’s done, type “Weapons.” and the name of the weapon you want this unit to have, repeat this step for multiple weapons
4. If your unit is going to walk on more than two legs, follow these steps:
   a. Type “Movement.MovementMultipedal()”. This will tell it that this is a multipedal unit
   b. Then type “Movement.LegDistanceFromCenter()” and input two numbers, this tells it where to place the legs relative to the hitbox center
   c. After that, type “Movement.MovementPlayerControlled()” this tells it that the player controls this unit
   d. Once you have those, type “Textures.TextureName()” and put in the directory and file name of the texture for its main body in quotes. This 
   e. tells the game what the unit should look like
   f. On the next line, type “Textures.MultipedalUpperLegTexture()” and put the directory and file name for the upper leg in quotes.
   g. After that, type “Textures.MultipedalKneeLegTexture()” and put the directory and file name for the knee in quotes
   h. After that, type “Textures.MultipedalLowerLegTexture()” and put the directory and file name for the lower leg in quotes
   i. After that, type “Textures.MultipedalFootLegTexture()” and put the directory and file name for the foot in quotes
   j. Once that’s done, type “Weapons.” and the name of the weapon you want this unit to have, repeat this step for multiple weapons
5. If your unit is going to move like a snake, follow these steps:
   a. Type “Movement.MovementMultipedal()”. This will tell it that this is a multipedal unit
   b. After that, type “Movement.MovementPlayerControlled()” this tells it that the player controls this unit
   c. Once you have those, type “Textures.TextureName()” and put in the directory and file name of the texture for its main body in quotes. This tells the game what the unit should look like
   d. On the next line, type “Textures.MultipedalUpperLegTexture()” and put the directory and file name for the upper leg in quotes(leave this blank if it doesn’t have a asset for this or doesn’t use it)
   e. After that, type “Textures.MultipedalKneeLegTexture()” and put the directory and file name for the knee in quotes(leave this blank if it doesn’t have a asset for this or doesn’t use it)
   f. After that, type “Textures.MultipedalLowerLegTexture()” and put the directory and file name for the lower leg in quotes(leave this blank if it doesn’t have a asset for this or doesn’t use it)
   g. After that, type “Textures.MultipedalFootLegTexture()” and put the directory and file name for the foot in quotes(leave this blank if it doesn’t have a asset for this or doesn’t use it)
   h. Once that’s done, type “Weapons.” and the name of the weapon you want this unit to have, repeat this step for multiple weapons

**Weapon Creation**
1. Open the Weapons.py file
2. At the top, add a variable name of your choosing(must have a X or a Y) and do this twice(using X if you used Y or Y if you used X), make them both = to 0
3. Then, at the bottom, type “def” then the name of your weapon with a () on the end. In the () put the name of the first variable you made, a “, “ then the second variable you made
4. Inside this new “def” type “Weapons.WeaponCenter()” and put the X variable you made in the first slot, separated by a “, “ followed by your Y variable. This tells it where each unit should have its weapon placed(and that it can be changed across each unit)
5. On the next line, type “Weapons.WeaponRotateLimits()” along with the left rotation limit in the first slot, followed by a “, “ then the right rotation limit
6. Next, type “Weapons.WeaponRotatePoint()” with “<your X variable> - <a number of your choosing>” in the first slot, a “, “ then “<your Y variable> - <a number of your choosing>”. This tells the code where it should rotate from
7. Under that, type “Weapons.WeaponAmmoType()” with your preferred ammo in the parenthesis. This tells it what type of ammo to shoot
8. On the next line, type “Weapons.BulletSpawnSide()” with the side of it you want the bullet to spawn on in the parenthesis. This tells it what side to spawn the bullet at.
9. After that, type “Weapons.WeaponTargetType()” with the first slot being what you want it to favor in quotes, spaced by “, “ then have what you want it to favor after the first, another “, “ and then the third thing for it to target.
10. Next, type “Weapons.WeaponParent()” with the name of the parent in the parenthesis and in quotes. This tells it where to place the weapon relative to the center of the parent
11. On the last line, type “Textures.WeaponTextureName()” with the name and directory of the weapon texture in quotes within the parenthesis.
