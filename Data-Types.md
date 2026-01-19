Data Types are what contains your mod's logic.
Within a lua script, initializing a Data Types allows you to get functions and variables associated to those types.

# global_data()
Creates a new global data, can contain functions that are called consistently.

## Global Data Functions & Variables
Syntax to use these is "global_data.[insert var or func]"
### FUNCTION - Step()
Calls every frame while the Star of Providence instance is running.

### FUNCTION - Draw() 
Calls every frame while the Star of Providence instance is running.
Drawing functions can be called from here, the result will be placed on the same layer as enemies, projectiles and player.

### FUNCTION - DrawUI()
Calls every frame. Drawing functions can be called from here, the result will be placed ABOVE the game view.

# enemy_data(string name)
Creates a new enemy data with the given name.
This name will determine which enemy type the enemy data will target and change.
If the given name does not exist inside of Star of Providence, it will register a new enemy with Star Of Providence.
This enemy can also be a miniboss or a boss.

## Enemy Data Functions & Variables
Syntax to use these is "enemy_data.[insert var or func]"

### BOOL - Miniboss
If set to true, the enemy will count as a miniboss.

### BOOL - Boss
If set to true, the enemy will count as a boss. This should not be true if the Miniboss bool is already true!

### INT - BossFloor
When the boss is added to Star of Providence, it will be added to the spawnpool of the given floor 
(1 = Excavation, 2 = Archives, 3 = Maintenance Systems...)

### FUNCTION - Create(obj enemyId)
Calls when the enemy at the given ID is created.

### FUNCTION - Destroy(obj enemyId)
Calls when the enemy at the given ID is destroyed.

### FUNCTION - Step(obj enemyId)
Calls every frame the enemy at the given ID is alive.

### FUNCTION - Draw(obj enemyId)
Calls every frame the enemy at the given ID is alive.
Drawing functions can only be called from here.

### FUNCTION - TakeDamage(obj enemyId, dmg damageTaken)
Calls when the enemy at the given ID takes damage.
dmg is passed as the amount of damage taken.

### FUNCTION - BossIntro(obj introObject)
Calls on custom bosses only.
The given ID is not the boss itself, it is instead the intro object which handles spawn animations and text.

### FUNCTION - BossBackground(obj, introObject) 
Similar to the BossIntro function.
Can draw sprites as the background of the boss fight.

### FUNCTION(BOOL) - ShouldForceBoss()
Returns true or false.
If this function returns true when entering a boss fight, your custom boss is guaranteed to spawn no matter the floor.
