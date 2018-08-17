```
Vehicle.delete()
Vehicle.detonate()
Vehicle.isValid() - boolean
Vehicle.respawn()
Vehicle.damage -  VehicleDamage
Vehicle.syncReasonOrdinal -  integer
Vehicle.speed -  Vector
Vehicle.radio -  integer
Vehicle.getHandlingRule(int ruleIndex) | setHandlingRule(int ruleIndex, double value)
Vehicle.valid -  boolean
Vehicle.world -  integer
Vehicle.turrentRotation -  Rotation2d
Vehicle.pos -  Vector
Vehicle.taxiLight -  boolean
Vehicle.spawnRotationEuler -  Vector
Vehicle.damageHex -  integer
Vehicle.model -  integer
Vehicle.id -  integer
Vehicle.idleRespawnTimeout -  integer
Vehicle.spawnRotation -  Quaternion
Vehicle.immunities -  VehicleImmunity
Vehicle.setTurnSpeed(float x, float y, float z, boolean add, boolean relative)
Vehicle.getTurnSpeed(boolean relative) -  vector
Vehicle.rotation -  Quaternion 
Vehicle.HP -  float
Vehicle.syncController -  Player
Vehicle.lightsData -  integer
Vehicle.immunityFlags -  integer
Vehicle.rotationEuler -  Vector
Vehicle.syncReason -  VehicleSyncReason
Vehicle.isStreamedForPlayer(player) -  boolean
Vehicle.wrecked -  boolean
Vehicle.occupant -  Player
Vehicle.spawnPos -  Vector
Vehicle.hasOption(int optionID) |  setOption(VehicleOption setting, boolean value)
Vehicle.colours -  VehicleColours | setColours(int primary, int secondary)
```
# VehicleColours
```
VehicleColours.primary - integer
VehicleColours.secondary - integer
------------------------------
Contructor:  VehicleColours(int primary, int secondary) 
```
# VehicleDamage
```
VehicleDamage.Door.FrontLeft - integer
VehicleDamage.Door.FrontRight - integer
VehicleDamage.Door.RearLeft - integer
VehicleDamage.Door.RearRight - integer
VehicleDamage.Door.Bonnet - integer
VehicleDamage.Door.Boot - integer

VehicleDamage.DoorStatus.Undamaged - integer
VehicleDamage.DoorStatus.Damaged - integer
VehicleDamage.DoorStatus.Flapping - integer
VehicleDamage.DoorStatus.Detached - integer

VehicleDamage.Panel.LeftWing - integer
VehicleDamage.Panel.RightWing - integer
VehicleDamage.Panel.FrontBumper - integer
VehicleDamage.Panel.RearBumper - integer
VehicleDamage.Panel.Windscreen - integer

VehicleDamage.PanelStatus.Undamaged - integer
VehicleDamage.PanelStatus.Damaged - integer
VehicleDamage.PanelStatus.Detached - integer

VehicleDamage.TyreStatus.Undamaged - integer
VehicleDamage.TyreStatus.Flat - integer
VehicleDamage.TyreStatus.Detached - integer

VehicleDamage.Tyre.LeftFront - integer
VehicleDamage.Tyre.LeftRear - integer
VehicleDamage.Tyre.RightFront - integer
VehicleDamage.Tyre.RightRear - integer

VehicleDamage.getTyreStatus(integer tyre)  - integer
VehicleDamage.setTyreStatus(integer tyre, integer tyreStatus) 
VehicleDamage.setPanelStatus(integer panel, integer panelStatus)
VehicleDamage.getPanelStatus(integer panel)   - integer
VehicleDamage.getTyreShift(integer tyre) - integer
VehicleDamage.damage - integer
VehicleDamage.getPanelShift(integer panel)  - integer
VehicleDamage.getDoorStatus(integer door)  - integer
VehicleDamage.setDoorStatus(integer door, integer doorStatus)
VehicleDamage.getDoorShift(integer door)

Contructor:  VehicleDamage(int damage) 
```
# Rotation2d
```
Rotation2d.horizontal - float
Rotation2d.vertical - float
----------------------
Contructor:  Rotation2d(float horizontal, float vertical) 
```
# VehicleImmunity
```
VehicleImmunity.BulletProof - integer
VehicleImmunity.FireProof - integer
VehicleImmunity.ExplosionProof - integer
VehicleImmunity.CollisionProof - integer
VehicleImmunity.MeleeProof - integer
VehicleImmunity.Windows - integer
VehicleImmunity.Tyres - integer
VehicleImmunity.FlipDamage - integer

VehicleImmunity.hex - integer
----------------------
Contructor:  VehicleImmunity(integer... flags) 
```

# VehicleSyncReason
```
VehicleSyncReason.NotSynced - integer
VehicleSyncReason.Driver - integer
VehicleSyncReason.PreviousDriver - integer
VehicleSyncReason.Passenger - integer
VehicleSyncReason.Near - integer
```
# VehicleOption
```
VehicleOption.DoorsLocked - integer
VehicleOption.Alarm - integer
VehicleOption.Lights - integer
VehicleOption.RadioLocked - integer
VehicleOption.Ghost - integer
VehicleOption.Siren - integer
VehicleOption.SingleUse - integer 