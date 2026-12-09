# Adding Content

The game has **16 characters, 9 weapons and 8 armours**. Ids must match between JavaScript and Rust.

## Id tables

| Kind | Engine ids |
|---|---|
| Heroes | 0 Captain America, 1 Hulk, 2 Spider-Man, 6 Iron Man, 7 Thor, 8 Black Panther, 9 Doctor Strange, 10 Captain Marvel |
| Villains | 3 Red Skull, 4 Thanos, 5 Loki, 11 Ultron, 12 Hela, 13 Green Goblin, 14 Killmonger, 15 Venom |
| Weapons | 0 shield, 1 gauntlet, 2 Mjolnir, 3 claws, 4 Stormbreaker, 5 staff, 6 web shooters, 7 spear, 8 Iron Man Suit |
| Armours | 0 Nano, 1 Weave, 2 Hulkbuster, 3 Asgardian, 4 Kinetic, 5 Kevlar, 6 Mantle, 7 Adamantium |

## New weapon

1. `js/weapon/MyWeapon.js` (class name = file name):
   ```js
   class Stormbreaker extends Weapon {
       constructor() {
           super();
           this.setBaseDamage(150);
           this.setDexterityCost(28);
           this.setType("Stormbreaker");
           this.setArt("storm");
           this.setTagline("Heaviest: crushing axe");
       } // constructor

       strike(player, armour, attackChoice) { /* hit roll + damage */ } // strike()
   } // class
   ```
2. `Art.js`: add an icon to `WSVG`.
3. `index.html`: add a `<script>` line.
4. `Battle.js`: add the class to the end of `WEAPONS`.
5. `rig.rs`: add the 3D model and use the new id (`is_beam()` in `rig.rs` decides beam vs. thrown).
6. Rebuild the engine and re-embed it.

## New armour

Same steps, with `setArmourEffectiveness(damage)`, the icon in `ASVG`, `ARMOURS` in `Battle.js`, and the `plate_n()` / `ar_*()` helpers in `rig.rs`.

## New character

1. `js/warrior/MyHero.js` extends `Warrior` (min and bonus health, strength, dexterity, type, catchphrase, art key, tagline).
2. `Art.js`: add an entry to `D`.
3. `AudioManager.js`: add a theme (the array index is the engine id).
4. `Battle.js`: add the class to `HEROES` or `VILLAINS` and its engine id to `HERO_IDS` or `VILLAIN_IDS`.
5. `rig.rs`: one more row in `PALT` and one value in `SCALE`, `BULK`, `METAL`, plus the `head()` branch.
6. `index.html`: script line.

## Test checklist

- Every card can be picked.
- A full battle ends on the win/lose screen.
- Play again and Quit both work.
- Open the Esc menu in a battle, restart, and open the settings.
- No errors in the browser console.
