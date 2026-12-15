# Stickfront

A 3D stickman battlefield shooter, inspired by Star Wars Battlefront. Blue stickmen against red stickmen, with blaster bolts. Stickmen who get knocked out fall over and vanish in a puff of dust.

The whole game is one file, `index.html`. It runs in any modern browser on a phone or a computer and uses [three.js](https://threejs.org/) r128, loaded from cdnjs.

## Play

Open `index.html` in a browser. To play online, turn on GitHub Pages for this repo (Settings → Pages → deploy from the `main` branch). The game will then be at `https://<your-username>.github.io/Stickfront/`.

It's built for a phone held sideways, and it also works with a mouse and keyboard.

## Features

- **Two maps**
  - **Desert:** a sunset canyon with rock caves, watchtowers, stacked containers with a bridge, two underground bunkers and two trenches.
  - **Jungle:** giant trees with decks up high, a stepped stone temple with catacombs underneath, trenches and hidden bunkers.
- **Three game types**
  - **Conquest:** capture posts A, B and C and drain the other team's reinforcements.
  - **Deathmatch:** first team to the knockout target wins.
  - **Survival:** fight waves of red stickmen that grow every round.
- **Setup screen:** choose the map, game type, team sizes (1–16 per side), difficulty, number of grenades, whether pickups are on, and a loadout of 2 weapons.
- **Weapons:** rifle, repeater, shotgun, sniper (hits instantly) and rocket launcher. Weapons overheat if you fire too long. Aiming zooms you into first person.
- **Grenades** bounce off walls and explode after about 2 seconds.
- **Pickups:** med kit, shield, damage boost, speed boost, no overheat, extra grenades, and weapon upgrades of up to 3 stars.
- **Getting around:** jump pads, stairs, rooftops, and bushes that hide you from enemies farther than about 6 steps away.

## Controls

| Action | Phone (held sideways) | Keyboard and mouse |
|---|---|---|
| Move | Left thumb stick (push all the way to sprint) | WASD (Shift to sprint) |
| Look | Drag with your right thumb | Mouse (click to lock it) |
| Shoot | Hold FIRE, and drag it to aim | Left-click |
| Aim / zoom | AIM button (switches on and off) | Hold right-click |
| Grenade | NADE button | G |
| Jump | JUMP button | Space |
| Switch weapon | Tap a weapon at the top | 1 or 2, Q, or the mouse wheel |
