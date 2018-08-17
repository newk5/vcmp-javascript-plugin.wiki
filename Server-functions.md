```
server.createCheckPoint(Player player, integer worldId, boolean isSphere, Vector position, Colour colour, float radius);
server.addPlayerClass(integer teamId, integer colourHex, integer modelId, float x, float y, float z, float angle, integer weaponOne, integer weaponOneAmmo, integer weaponTwo, integer weaponTwoAmmo, integer weaponThree, integer weaponThreeAmmo);
server.sendClientMsg(Player recipient, Colour colour, String message);
server.sendGameMessage(Player recipient, integer type, String message);
server.getServerVersion();
server.getServerPort();
server.setServerName(String name);
server.getServerName();
server.setPlayerLimit(integer playerLimit);
server.getPlayerLimit();
server.setServerPassword(String password);
server.getServerPassword();
server.setGameModeText(String gameMode);
server.getGameModeText();
server.shutdownServer();
server.setWorldBounds(MapBounds bounds);
server.getWorldBounds();
server.setWastedSettings(WastedSettings settings);
server.getWastedSettings();
server.setTimeRate(integer timeRate);
server.getTimeRate();
server.setHour(integer hour);
server.getHour();
server.setMinute(integer minute);
server.getMinute();
server.setWeather(integer weather);
server.getWeather();
server.setGravity(float gravity);
server.getGravity();
server.setGameSpeed(float gameSpeed);
server.getGameSpeed();
server.setWaterLevel(float waterLevel);
server.getWaterLevel();
server.setAltitudeLimit(float altitudeLimit);
server.getAltitudeLimit();
server.setKillCommandDelay(integer delayMillis);
server.getKillCommandDelay();
server.setVehiclesForcedRespawnAltitude(float height);
server.getVehiclesForcedRespawnAltitude();
server.setOption(ServerOption setting, boolean value);
server.getOption(ServerOption setting);
server.createExplosion(integer worldId, integer type, Vector position, Player responsiblePlayer, boolean atGroundLevel);
server.playSound(integer worldId, integer soundId, Vector pos);
server.hideMapObject(integer modelId, Vector position);
server.showMapObject(integer modelId, Vector position);
server.showAllMapObjects();
server.setWeaponDataValue(integer weaponId, WeaponField field, float value);
server.getWeaponDataValue(integer weaponId, WeaponField field);
server.resetWeaponDataValue(integer weaponId, WeaponField field);
server.isWeaponDataValueModified(integer weaponId, WeaponField field);
server.resetWeaponData(integer weaponId);
server.resetAllWeaponData();
server.setFallTimer(integer ms);
server.getFallTimer();
server.getUnusedKeybindSlot();
server.getKeyBind(integer keyBindId);
server.registerKeyBind(KeyBind keyBind);
server.registerKeyBind(integer keyBindId, boolean onRelease, integer keyOne, integer keyTwo, integer keyThree);
server.removeKeyBind(integer keyBindId);
server.removeAllKeyBinds();
server.createCoordBlip(CoordBlipInfo info);
server.destroyCoordBlip(integer index);
server.getCoordBlipInfo(integer index);
server.addRadioStream(integer radioId, String name, String url, boolean isListed);
server.removeRadioStream(integer radioId);
server.setSpawnScreenPlayerPos(Vector position);
server.setSpawnScreenCameraPos(Vector position);
server.setSpawnScreenCameraLookAt(Vector position);
server.banAddress(String ip);
server.unbanAddress(String ip);
server.isAddressBanned(String ip);
server.getPlayer(integer index);
server.kick(player);
server.findPlayer(String name);
server.createVehicle(integer modelId, integer worldId, Vector position, float angle, VehicleColours colours);
server.getVehicle(integer index);
server.resetAllVehicleHandlings();
server.handlingRuleExists(integer modelId, HandlingRule rule);
server.setHandlingRule(integer modelId, HandlingRule rule, float value);
server.getHandlingRule(integer modelId, HandlingRule rule);
server.resetHandlingRule(integer modelId, HandlingRule rule);
server.resetHandling(integer modelId);
server.getPickup(integer index);
server.createPickup(integer modelId, integer worldId, integer quantity, Vector position, integer alpha, boolean automatic);
server.getObject(integer index);
server.createObject(integer modelId, integer worldId, Vector position, integer alpha); 
server.getCheckPoint(integer index);
server.getAllPlayers()
server.getAllVehicles();
```
# ServerOption
```
ServerOption.SyncFrameLimiter - integer
ServerOption.FrameLimiter - integer
ServerOption.TaxiBoostJump - integer
ServerOption.DriveOnWater - integer
ServerOption.FastSwitch - integer
ServerOption.FriendlyFire - integer
ServerOption.DisableDriveby - integer
ServerOption.PerfectHandling - integer
ServerOption.FlyingCars - integer
ServerOption.JumpSwitch - integer
ServerOption.ShowMarkers - integer
ServerOption.ShowOnlyTeamMarkers - integer
ServerOption.StuntBike - integer
ServerOption.ShootInAir - integer
ServerOption.ShowNameTags - integer
ServerOption.AutoJoinMessages - integer
ServerOption.AutoDeathMessages - integer
ServerOption.ChatTags - integer
ServerOption.UseClasses - integer
ServerOption.Wallglitch - integer
ServerOption.DisableBackfaceCulling - integer
ServerOption.DisableHeliBladeDamage - integer
```
# WastedSettings
```
WastedSettings.deathTimeMillis - integer
WastedSettings.fadeTimeMillis - integer
WastedSettings.fadeInSpeed - float
WastedSettings.fadeOutSpeed - float
WastedSettings.fadeColour - Colour
WastedSettings.corpseFadeStart - integer
WastedSettings.corpseFadeDuration - integer
------------
Constructor: WastedSettings(int deathTimeMillis, int fadeTimeMillis, float fadeInSpeed, float fadeOutSpeed, Colour fadeColour, int corpseFadeStart, int corpseFadeDuration)
```
# MapBounds
```
MapBounds.maxX - float
MapBounds.minX - float
MapBounds.maxY - float
MapBounds.minY - float
---------------
Constructor: MapBounds(float maxX, float minX, float maxY, float minY)
```
# WeaponField
```
WeaponField.Unused,
WeaponField.FireType,
WeaponField.Range,
WeaponField.FiringRate,
WeaponField.Reload,
WeaponField.ClipSize,
WeaponField.Damage,
WeaponField.Speed,
WeaponField.Radius,
WeaponField.LifeSpan,
WeaponField.Spread,
WeaponField.FireOffsetX,
WeaponField.FireOffsetY,
WeaponField.FireOffsetZ,
WeaponField.AnimGroup,
WeaponField.AnimLoopStart,
WeaponField.AnimLoopEnd,
WeaponField.AnimFirePos,
WeaponField.AnimTwoLoopStart,
WeaponField.AnimTwoLoopEnd,
WeaponField.AnimTwoFirePos,
WeaponField.AnimBreakoutPos,
WeaponField.ModelId,
WeaponField.ModelTwoId,
WeaponField.Flags,
WeaponField.WeaponSlot
```
# HandlingRule
```
HandlingRule.None,
HandlingRule.Mass,
HandlingRule.DimensionsX,
HandlingRule.DimensionsY,
HandlingRule.DimensionsZ,
HandlingRule.CentreOfMassX,
HandlingRule.CentreOfMassY,
HandlingRule.CentreOfMassZ,
HandlingRule.PercentSubmerged,
HandlingRule.TractionMultiplier,
HandlingRule.TractionLoss,
HandlingRule.TractionBias,
HandlingRule.NumberOfGears,
HandlingRule.MaxSpeed,
HandlingRule.Acceleration,
HandlingRule.DriveType,
HandlingRule.EngineType,
HandlingRule.BrakeDeceleration,
HandlingRule.BrakeBias,
HandlingRule.SteeringLock,
HandlingRule.SuspensionForceLevel,
HandlingRule.SuspensionDampening,
HandlingRule.SeatOffset,
HandlingRule.DamageMultiplier,
HandlingRule.SuspensionUpperLimit,
HandlingRule.SuspensionLowerLimit,
HandlingRule.SuspensionBias,
HandlingRule.SuspensionAntiDive,
HandlingRule.Flags,
HandlingRule.LightsFront,
HandlingRule.LightsRear,
HandlingRule.SuperiorGrip,
HandlingRule.FlyingMode,
HandlingRule.DriveOnWater