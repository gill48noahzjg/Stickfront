# Stickfront

**Play it:** https://stickfront.onrender.com (also at https://gill48noahzjg.github.io/Stickfront/). Updates automatically with every change.


A 3D stickman battlefield shooter, inspired by Star Wars Battlefront. Blue stickmen against red stickmen, with blaster bolts. Stickmen who get knocked out fall over and vanish in a puff of dust.

The whole game is one file, `index.html`. It runs in any modern browser on a phone or a computer and uses [three.js](https://threejs.org/) r128, loaded from cdnjs.

## Play

Open `index.html` in a browser.

### Play online from the website (no Claude account needed)

1. Make the repo public: Settings → General → Danger Zone → Change visibility → Public. (Free GitHub accounts only get Pages on public repos.)
2. Turn on Pages: Settings → Pages → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save.
3. After a minute or two the game is at `https://gill48noahzjg.github.io/Stickfront/`. Send that link to your friends.

On the website, phones talk through the free public [EMQX MQTT relay](https://www.emqx.com/en/mqtt/public-mqtt5-broker) over a secure web connection, so it works on mobile data and most Wi-Fi. Games don't show up in a list there: the host taps **Host a game** and texts the code, and friends type it under **Join with a code**. The relay is public, so don't put anything private in your player name.

It's built for a phone held sideways, and it also works with a mouse and keyboard.

## Crouch

Tap **CROUCH** (or press C or Left Ctrl on a computer) to drop low. You move at a careful walk, can't sprint, and are a smaller target, so low cover like sandbags blocks shots and bots' line of sight. Jump or tap Crouch again to stand. Online, other players see you crouch.

## Pause

Tap the pause button in the top-left corner (or press Escape or P on a computer). Playing alone, the game freezes and you can resume or go back to the menu. Online, the battle keeps going: guests can leave, and the host can go back to the lobby, which ends the battle for everyone.

## Maps

- **Map size:** Small (the original, about 120 m across), Medium (about 170 m) or Large (about 230 m). On Desert and Jungle, bigger sizes keep the hand-made middle and add generated outskirts with towers, jump pads, walls, cover and extra pickups. Holdout buildings are always Small.
- **Random:** a brand-new battlefield every battle (and never the same look twice in a row), in one of five looks (Sunset Dunes, Noon Badlands, Dusk Canyon, Misty Jungle, Green Highlands). Bunkers, trenches, towers, walls, trees and cover are placed in mirrored pairs so both teams get a fair half. Online, everyone gets the same map because the host shares the map's seed.

## Sound

- Softer, filtered sound effects with a limit on how many play at once. Your own sounds come first, distant bot fire is thinned out, and a limiter keeps loud moments from distorting.
- Generated background music with moods for the menu, battles, jungle maps, fast modes, Dino Rounds and Shadow Strike.
- Music (Off, Low, Medium, High) and Sound effects (Low, Medium, High) settings on the setup screen.

## Features

- **Two maps**
  - **Desert:** a sunset canyon with rock caves, watchtowers, stacked containers with a bridge, two underground bunkers and two trenches.
  - **Jungle:** giant trees with decks up high, a stepped stone temple with catacombs underneath, trenches and hidden bunkers.
- **Four game types**
  - **Conquest:** capture posts A, B and C and drain the other team's reinforcements.
  - **Deathmatch:** first team to the knockout target wins.
  - **Survival:** fight waves of red stickmen that grow every round.
  - **Dino Rounds:** round-based dinosaur survival, inspired by Call of Duty Zombies. Details below.
- **Setup screen:** choose the map, game type, team sizes (1–16 per side), difficulty, number of grenades, whether pickups and jetpacks are on, and a loadout of 2 weapons.
- **11 weapons (pick 2):**
  - **Rifle, Magnum, Shotgun:** the basics. The Magnum is a heavy revolver: slow, but two hits knock out (one to the head).
  - **Sniper:** hits instantly.
  - **Rocket:** explodes and hits groups.
  - **Bouncer:** bolts ricochet off walls up to 3 times.
  - **Freeze Ray:** a short beam that nearly freezes enemies in place: they move at 15% speed and attack far more slowly.
  - **Chain Zapper:** lightning that jumps between up to 3 enemies.
  - **Seeker:** homing missiles.
  - **Minigun:** spins up into a bolt storm.
  - **Railgun:** charges up, then shoots through every enemy in a line.

  Weapons overheat if you fire too long. Aiming zooms you into first person.
- **Vehicles:** four mounted heavy turrets per map, plus one hover tank for each team. A tank has 600 health and fires explosive shells, and its turret follows your aim. It respawns 22 seconds after it's destroyed. Bots use turrets and drive tanks too.
- **Jetpacks** (setup option): hold JUMP in the air to fly. A fuel bar shows what's left, and fuel refills on the ground.
- **Grenades** bounce off walls and explode after about 2 seconds.
- **Pickups:** med kit, shield, damage boost, speed boost, no overheat, extra grenades, and weapon upgrades of up to 3 stars.
- **Getting around:** jump pads, stairs, rooftops, and bushes that hide you from enemies farther than about 6 steps away.

## Online play

Play with friends on different phones and computers at the same time. Tap **Online** on the setup screen.

- **Host a game:** the battle uses the map, game type, team sizes and difficulty from the setup screen. Choose **Co-op** (everyone on blue against red bots) or **Versus** (each player picks blue or red). Bots fill the empty spots on each team.
- **Join a game:** open games show up on the Online screen. If a game doesn't show up, type the host's 5-character code under **Join with a code**. Pick your team (in Versus) and your 2 weapons, then tap **I'm ready**.
- **Waiting room:** the host's lobby shows the game code and every player who has joined, each marked **Ready** or **Not ready**, with a count such as "1 of 2 ready". The host hears a chime and sees a message when someone joins or gets ready. When everyone is ready, the Start button turns green.
- **Hosting bar:** if the host goes back to the setup screen, a bar across the top keeps showing the code, how many are waiting and how many are ready, with a Start battle button once everyone is ready.
- Online works for every game type. Survival and Dino Rounds are always co-op.
- **Teams and bots:** the lobby shows the Blue and Red teams side by side, with every player and each team's bots. Each player picks Blue or Red, and the host sets how many bots each team gets (from 0). Survival and Dino Rounds put everyone on blue.
- **Free-for-all:** no teams, everyone fights everyone, and the first to the knockout target (10, 20, 30 or 50) wins. Works offline and online. Bots start at 0 and can be added. Everyone shows in gold, and the top of the screen shows your score and the leader's.
- **Shadow Strike** (online Versus only): stand still and you vanish completely, move and everyone can see you. Both teams start each round on opposite sides with shurikens only (two hits knock out, one to the head). Knocked out means out until the next round, and the last team standing wins the round. First to 3, 5 or 7 rounds wins. No jetpacks, grenades, vehicles or pickups. You see yourself as a faint ghost while you're hidden, and a tag at the top says Hidden or Visible. **Sneak:** crouch-walking keeps you hidden while you move. **Smoke bombs:** each round you get 2 (they replace grenades). They pop into a large cloud for about 14 seconds. Anyone inside stays hidden even while running, and the cloud blocks the view through it.
- **Dino Rounds online:** the host runs the dinosaurs and rounds for everyone. Each player earns and spends their own points. Weapons, perks and upgrades you buy are yours alone. Opening doors and barricades opens them for everyone, and anyone can rebuild the boards in Holdout. Power-up drops work for the whole team. The Mystery Crate rolls on your own screen.
- The host's device runs the battle, so the host needs to keep the game open. If the host's screen locks, the battle pauses for everyone, and if the host leaves, the game ends.
- Everyone can use turrets and their own team's hover tank. For friends, the vehicle responds a moment after their input, because the host's device moves it.
- Online play needs the claude.ai version of the page, with each friend signed in and the page shared with them.

## Controls

| Action | Phone (held sideways) | Keyboard and mouse |
|---|---|---|
| Move | Left thumb stick (push all the way to sprint) | WASD (Shift to sprint) |
| Look | Drag with your right thumb | Mouse (click to lock it) |
| Shoot | Hold FIRE, and drag it to aim | Left-click |
| Aim / zoom | AIM button (switches on and off) | Hold right-click |
| Grenade | NADE button | G |
| Jump / jetpack | JUMP button (hold it in the air) | Space (hold it in the air) |
| Enter or exit a turret or tank | USE button | E |
| Switch weapon | Tap a weapon at the top | 1 or 2, Q, or the mouse wheel |

## Dino Rounds

You start with a rifle and 500 points, and each round brings more dinosaurs.

**Setup options for Dino Rounds**
- **Arena: Open field** puts you on the Desert or Jungle map.
- **Arena: Holdout** puts you inside a building:
  - **Outpost:** concrete, in the desert.
  - **Lodge:** timber, in the jungle.

  Each building has two floors, a basement, several rooms and doors you buy to open. Dinosaurs rip the boards off the entrances to get in, and you hold E (or the FIX button) by an entrance to rebuild the boards for +10 points each. Jetpacks are off indoors, and an Alpha Raptor replaces the T-Rex.
- **Enemy stickmen:** None (just dinosaurs) up to 16. Red stickmen fight both you and the dinosaurs.

**Dinosaurs**
- **Raptor:** fast, and leaps up at you.
- **Spitter:** keeps its distance and spits acid that slows you down.
- **Trike:** charges and knocks you back.
- **T-Rex:** a boss that arrives every 5th round in Open field.
- **Alpha Raptor:** the boss for every 5th round in Holdout.

**Points:** +10 per hit (shots that do at least 10 damage), plus a bonus for each kill (+40 more for a headshot).

**What to spend points on**

| Station | Cost | What it does |
|---|---|---|
| Weapon stands | 900–1500 | Magnum, Shotgun, Bouncer, Sniper (on a tower or tree deck) and Freeze Ray |
| Mystery Crate | 950 | A random weapon, including ones you can't buy from a stand |
| Tough Shell | 2500 | Double health |
| Cool Core | 2000 | Weapons heat half as fast |
| Double Shot | 2000 | Fire 35% faster |
| Swift Feet | 2000 | Run 20% faster |
| Second Wind | 1500 | Get back up once instead of going down |
| Barricades | 750–1000 | Open the way into the underground bunker |
| Upgrade Station | 5000 | Double damage and less heat for the weapon in your hand. It sits underground behind the barricades. |

You lose all your perks when you go down.

**Power-ups** sometimes drop from dinosaurs you knock out:
- **Insta-Smash:** any hit knocks a dinosaur out.
- **Double Points:** points count twice.
- **Meteor Strike:** wipes out every dinosaur on the map.
- **Cool Down:** resets weapon heat and stops overheating.
- **Bonus Points:** extra points.

If you go down, you come back next round as long as a teammate survives.

