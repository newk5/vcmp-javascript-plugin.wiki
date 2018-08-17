```
Player.standingOnObject -  GameObject
Player.HP -  float
Player.gameKeys -  integer
Player.armour -  float
Player.score -  integer
Player.cameraLocked -  boolean
Player.action -  integer
Player.getWeaponAtSlot(integer slot)  -  integer
Player.state  -  integer
Player.id  -  integer
Player.isValid() - boolean
Player.getAmmoAtSlot(integer slot) -  integer
Player.UID2 -  string
Player.IP -  string
Player.onFire -  boolean
Player.setAnimation(int groupId, int animationId)
Player.UID -  string
Player.playerClass -  integer
Player.crouching -  boolean
Player.secondaryWorld -  integer
Player.name -  string
Player.putInVehicle(Vehicle v, int slot, boolean makeRoom, boolean warp)
Player.redirectToServer(String address, int port, String serverPassword, String userPassword)
Player.removeAllWeapons()
Player.removeFromVehicle() -  boolean
Player.removeWeapon(int weaponID)
Player.requestModuleList()
Player.restoreCamera()
Player.typing -  boolean
Player.spectateTarget -  player 
Player.cameraPosition -  Vector
Player.UniqueID -  integer
Player.hasOption(playerOption) |  Player.setOption(int settingId, boolean value)
Player.spawned -  boolean
Player.away -  boolean
Player.ping -  integer
Player.FPS -  double
Player.giveMoney(int ammount)
Player.giveWeapon(int wepID, int ammo)
Player.skin -  integer
Player.admin -  boolean
Player.weaponAmmo  -  integer
Player.aimDirection -  Vector
Player.speed -  Vector
Player.standingOnVehicle -  Vehicle
Player.vehicle -  Vehicle
Player.valid -  boolean
Player.weapon -  integer
Player.world -  integer
Player.pos -  Vector
Player.alpha -  integer | player.setAlpha(int alpha, int fadetime)
Player.aimPosition -  Vector
Player.uniqueWorld -  integer
Player.immunities -  PlayerImmunity
Player.heading -  float;
Player.colourHex -  integer
Player.team -  integer
Player.colour -  Colour
Player.inVehicleStatus -  integer
Player.setCameraPos(x, y, z, lookX, lookY, lookZ)
Player.immunityFlags -  integer
Player.weaponSlot -  integer
Player.money -  integer
Player.inVehicleSlot -  integer
Player.isStreamedForPlayer(player) -  boolean
Player.wantedLevel - integer
Player.addSpeed(x,y,z)
Player.ban()
Player.forceSelect()
Player.forceSpawn()
Player.isCompatibleWithWorld(int world) -  boolean
```

# PlayerImmunity
```
PlayerImmunity.BulletProof - integer
PlayerImmunity.FireProof - integer
PlayerImmunity.ExplosionProof - integer
PlayerImmunity.CollisionProof - integer
PlayerImmunity.MeleeProof - integer
PlayerImmunity.CannotFall - integer
PlayerImmunity.NoCriticals - integer
```
# PlayerOption
```
PlayerOption.Controllable - integer
PlayerOption.CanDriveby - integer
PlayerOption.WhiteScanlines - integer
PlayerOption.GreenScanlines - integer
PlayerOption.Widescreen - integer
PlayerOption.ShowMarkers - integer
PlayerOption.CanAttack - integer
PlayerOption.HasMarker - integer
PlayerOption.ChatTagsEnabled - integer
PlayerOption.DrunkEffects - integer