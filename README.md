# Tactical Move

> **2D top-down tactical shooter inspired by Door Kickers**

[![Engine](https://img.shields.io/badge/Engine-Godot%204.7-478CBF?logo=godot-engine&logoColor=white)](#)
[![Platform](https://img.shields.io/badge/Platform-Desktop%20%7C%20Mobile-blue)](#)
[![Status](https://img.shields.io/badge/Status-Released-success)](#)

<a href="https://mexa123.itch.io/tactical-move">
  <img src="https://cdn.simpleicons.org/itchdotio/FA5C5C" alt="itch.io" width="24" height="24" valign="middle" />
  Itch.io game page
</a>
<br>

<a href="https://playgama.com/game/tactical-move">
  <img src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24'><rect width='24' height='24' rx='6' fill='%236C5CE7'/><path d='M8 6h5.5a4.5 4.5 0 0 1 0 9H11v3H8V6zm3 3v3h2.5a1.5 1.5 0 0 0 0-3H11z' fill='%23FFFFFF'/></svg>" alt="Playgama" width="24" height="24" valign="bottom"/>
  Playgama game page
</a>

## Gameplay Preview

![Gameplay preview](./docs/Tactical_Move_Gameplay.gif)

| Main Menu | Options Menu | Level Selection Menu
| :---: | :---: | :--: |
| ![Screenshot 1](./docs/Main_Menu.png) | ![Screenshot 2](./docs/Options_Menu.png) | ![Screenshot 3](./docs/Level_Selection_Menu.png) |

| Beach Level | House Level | Mobile Version |
| :---: | :---: | :---: |
| ![Screenshot 4](./docs/Beach_Level.png) | ![Screenshot 5](./docs/House_Level.png) | ![Screenshot 6](./docs/House_Level_Mobile_Version.jpg) |

---

## Key game features
- For each soldier you can set the point to move to, to look at while moving and to look at after he/she reaches destination.
- For each soldier you can set if he/she will ignore enemy, shoot at it locked on the target or just shoot it while passing by.
- Soldier's stats degrade while moving or being below 30% HP.
- Upgrade stats system - after each elimination you can upgrade stats (card is random). Also you can remove any applied upgrade.
- Only enemies within the "fog of war" (FoW) are visible to the soldier.
- 5 levels

---

## Technical focus
- **Design Patterns:**
  - **State:** State design pattern was used to represent Level and Weapon states.
    - **Level**
        - `Observation` - Player can only move the camera and see soldiers stats.
        - `Move` - Player can set up soldiers path and look direction.
        - `Upgrade` - Represents the upgrade menu.
        - `Action` - Soldiers move and fire at the enemies.
    - **Weapon**
        - `Idle` - Active when a soldier has no enemies within their line of sight.
        - `Shooting` - Active when a soldier is firing at the enemy.
        - `Reload` - Active when a soldier runs out of ammo.
  - **Strategy:** Strategy pattern was used to represent soldier's action towards enemies.
    - `Ignore_Enemy_Strategy` - When selected, soldier will not fire at the enemies.
    - `Move_Shoot_Following_Strategy` - When selected, soldier will lock at the target and shoot while moving towards set destination.
    - `Move_Shoot_Passing_Strategy` - Soldier will shoot at the enemies while moving towards set destination, but won't lock at the specific enemy.
    - `Stop_Shoot_Following_Strategy` - Soldier will stop moving, focus and fire at the first enemy he sees.
    - `Stop_Shoot_Passing_Strategy` - Soldier will stop moving, but he wont' lock at the specific enemy. He will fire at the enemies passing by.
  - **Stat**: Stat design pattern was used to manage the soldier's stats (movement speed, max ammo, precision, reaction time, weapon damage, reload speed and max travel distance). It's represented with the `Stat` and `StatModifier` classes. Stat class contains list of StatModifiers which allows player to add and remove any applied upgrade. Whenever the value of the stat must be applied, **get_value()** method from the `Stat` class is called.
    - `StatModifier` class:
    ```python
    class_name StatModifier
    extends Resource

    enum Type {
        FLAT, 
        PERCENT
    }

    var value: float
    var type: Type
    var source: Object #Player, Weapon

    func _init(p_value: float, p_type: Type, p_source: Object = null):
        value = p_value
        type = p_type
        source = p_source

    ```
    - **get_value()** method from the `Stat` class:
    ```python
    func get_value() -> float:
        var final_value = base_value
        var percent_sum = 0.0
        
        for mod in modifiers:
            if mod.type == StatModifier.Type.FLAT:
                final_value += mod.value
            elif mod.type == StatModifier.Type.PERCENT:
                percent_sum += mod.value
        final_value *= (1.0 + percent_sum)
        
        if max_value != 0.0 and final_value > max_value:
            final_value = max_value

        return max(0.0, final_value)
    ```
- **Encountered difficulties:** The biggest challenge to encounter while developing the game was how to optimize the web export, given that Playgama doesn't support multi-threading. Most of the time was spent on optimizing "fog of war" (FoW) for soldiers and detecting enemies. 
    - Instead of firing rays to represent a soldier's vision, in front of every soldier is cone shaped trigger area. For each enemy who is inside the area, single raycast is fired from a soldier to the enemy. If the ray manages to reach to the enemy it means the soldier can see that enemy, otherwise it can't.
---

## Assets

- **Sprites:** Drawn using [Piskel](https://www.piskelapp.com)
- **Effects:** [BfXr](https://www.bfxr.net)
- **Gunshot and reload sounds:** [Pixabay Sound Effects](https://pixabay.com/sound-effects)
- **Background music:** Made using [n-Track Studio 10](https://ntrack.com/digital-audio-workstation.php) (Demo version)
