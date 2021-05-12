Welcome to the ExtraEnemeyAbilities wiki!

Create a file in `plugins/rundown/custom/` named `AbilityConfig.json`


Example config showing all valid config options

```json
{
  "ExploderConfigs": {
    "1": {
      "Radius": 2.0,
      "Damage": 8,
      "NoiseMin": 0.0,
      "NoiseMax": 40.0,
      "InfectionAmount": 1.0,
      "NoExplosionOnDeath": true,
      "ColorData": {
        "r": 1.0,
        "g": 1.0,
        "b": 1.0,
        "a": 1.0
      }
    }
  },
  "ImmortalConfigs": {
    "1": {
        "Immortal": true
    }
  },
  "EMPConfigs": {
    "1": {
    "Radius": 1.0,
    "Duration": 1.0
    }
  }
}
```
## Exploder Config

### Radius
The size of the explosion, float.

### Damage
The damage done by the explosion, float. _(this is multiplied by 4, so a damage value of 1 will do 4 damage)_

### NoiseMin
The minimum noise range, float. The min range enemies will be alerted from

### NoiseMax
The max noise range, float. The max range enemies will be alerted from

### InfectionAmount
How much infection will be dealt to players inside the explosion, float.

### NoExplosionOnDeath
Will prevent detonation on death if set to true, bool.

### ColorData
The color of the exploder, RGBA.

## Immortal Config

### Immortal
Set to true to make the enemy impervious to all damage, bool.

## EMPConfigs
### VERY BROKEN, EXPECT THIS TO BREAK EVERYTHING IF USED

### Radius
The range of the EMP effect, float

### Duration
How long the emp effect lasts for, float