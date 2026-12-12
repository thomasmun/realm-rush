# Realm Rush

**A fast online party game about painting the realm in your color.** Run, dash, circle territory and snap your rivals' trails. Up to 4 players, on phone or laptop, right in the browser. No downloads, no accounts.

**Play now:** https://thomasmun.github.io/realm-rush/

A Munster.realm game by Thomas Mun.

---

## How to play

Most of the floor painted in your color when the timer runs out wins the round. Best total after 3 rounds wins the match.

| Action | Laptop | Phone (landscape) |
|---|---|---|
| Move | WASD or arrow keys | Thumb on the left half (the joystick follows you) |
| Dash | Space | Tap the right half |
| Use item | E | Yellow item button |
| Pause (solo) | Esc or P | Pause button |

### Loop capture
Step off your own color and your trail **glows**. Get back to your color to lock the trail in, and **everything you circled fills with your color**, rival tiles included.

While your trail is glowing it's vulnerable: if a rival **dashes through it, it snaps** and those tiles fade. Falling off the edge costs you your open trail too.

### Items
Crates give you an item to hold until you choose to use it. Players further behind get stronger items.

| Item | What it does |
|---|---|
| Rocket | Fires a 3-wide line of paint ahead of you, and snaps any trail it crosses |
| Ink Trap | Drops a trap. The next rival who steps on it is frozen and splashed with your color |
| Turbo | 3 seconds of extra speed and wider paint |
| Paint Bomb | Paints a circle around you |
| Shield | Blocks bumps for 5 seconds |
| Swap | Trade places with the leader |

Rare **gold crates** trigger a super power: Mega Size, Squad Up, Bounce Rush, and more in Crazy mode.

### Realm events and Overtime
- At **1:00** and **0:30** the realm throws a surprise:
  - **Paint Rain:** paint splats for whoever is in last place
  - **Bounce Pads:** launch you forward
  - **Crate Rush:** a burst of crates
- The last **15 seconds are Overtime**: faster music, wider paint, more crates.

### Edges
Bump rivals off the edge with a dash. You get a split second of grace at the edge to save yourself. Fall off and a quarter of your paint fades.

---

## Modes

| Mode | What it is |
|---|---|
| **Classic** | 3 rounds against bots |
| **Ranked** | Climb from Mud to Champions and unlock colors and skins |
| **Friends** | Make a room, share the 4-letter code or an invite link, and play online. Empty seats are filled with bots |
| **Crazy** | Super powers everywhere and 5 wild realms |

Before each round, everyone votes on the next realm. Some rounds add a twist: Low Gravity, Shrinking Map, Speed Rush or Paint Frenzy.

## Speed classes
Picked on the title screen. In Friends rooms, the host's choice applies to everyone.

| Class | Feel |
|---|---|
| **Chill** | Relaxed pace and forgiving edges |
| **Rush** | Standard speed (Ranked always uses Rush) |
| **Frenzy** | Fast, with more crates and smarter bots |
| **Mythic** | Top speed. Unlocked by winning a match on Frenzy |

## Realms

| Normal | Crazy |
|---|---|
| Sunset Plaza | Bounce Castle (bouncy maze) |
| Glacier Bay | Candy Clouds |
| Neon Arena | Disco Inferno (falling tiles) |
| Lotus Garden | Orbit Station (maze) |
| Lava Forge (falling tiles) | Pinball Party (bouncy maze) |
| Hedge Garden (maze) | |

---

## How online play works

- **The host's browser runs the match.** Guests send their controls and receive the game state about 30 times a second.
- **Guests see their own movement and paint instantly.** Their game predicts their own character, then lines it up with the host's version. Other players are shown slightly in the past, so their motion stays smooth.
- **Everyone connects through a small relay** on Cloudflare (Workers + Durable Objects), so rooms work on school Wi-Fi and mobile data. The relay only accepts connections from this site and stores nothing. Its code is in the [`realm-rush-rooms`](https://github.com/thomasmun/realm-rush-rooms) repo.
- **The host keeps the match running even if its tab is in the background.** If the host's laptop sleeps or the phone locks, though, the match pauses for everyone.

## Tech

- The whole game is one HTML file: plain JavaScript, Canvas 2D graphics and Web Audio sound. It uses no libraries and has no build step.
- Hosted on GitHub Pages.
- The online relay is a Cloudflare Worker with Durable Objects.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

## Credits

Designed and directed by **Thomas Mun** ([@munster.realm](https://www.tiktok.com/@munster.realm)), built with AI assistance.
