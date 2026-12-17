# Schwabelo Games

`index.html` is the landing page that links every game. Each game is a single HTML file, no build step.

# Neon Swarm

A fast arena survivor game. Open `neon-swarm.html` in any browser.

- **Move:** WASD / arrows (touch: drag left side)
- **Dash:** Space / Shift / click (touch: tap right side) — invincible while dashing
- **Shoot:** automatic at the nearest enemy; hold the mouse to aim manually
- Kill enemies, collect gems, level up and pick 1 of 3 upgrades. Boss every 75s.
- `P` pause, `M` mute. Best score is saved locally.

# Wildlands (open world)

Open `wildlands.html` in a browser. Endless procedurally generated world: biomes, day/night, survival (HP/food),
gathering, crafting, campfires, rafts, villages with quests and shops, watchtowers that reveal the map, chests,
and a Guardian boss. Saves automatically.

- WASD move · Shift sprint · mouse aim + click attack/gather · E interact · F eat · C craft · M map

# Fruit Legion (farm defense)

Open `farm.html` in a browser. A spinning farm wheel grows fruit soldiers to fight off waves of pests. Survive 15 waves.

- **The wheel:** sprinkler arms water your crops, harvester arms turn ripe fruit into soldiers, an optional planter arm replants for you.
- **Click** a dirt circle to plant (number keys 1-9, 0 and - pick the fruit) or to harvest a ripe fruit by hand; drag to paint. Click the battlefield to move the rally flag.
- **Fruit:** Apple Knight, Banana Thrower (boomerangs, hits flyers), Blueberry Swarm, Cherry Bomber, Pineapple Guard (thorns), Watermelon Tank, Lemon Zester (slows pests), Grape Slinger (bolts, hits flyers), Strawberry Medic (heals nearby soldiers), Chili Pepper (burns pests), Coconut Cannon (lobbed area blasts). Golden fruit = 3x stats. Hover a hotbar slot for its stats.
- **Harvester blades** slice crows that land on the wheel, so flyers aren't unbeatable before you own bananas.
- **Pests:** aphids, crows (eat crops, only bananas/cherries/grapes hit them in flight), beetles, snails, locusts (fast swarms), armored pillbugs, wasps (kamikaze flyers), grubs (split into aphids), mantises, and a Mole King boss every 5 waves.
- **Shop (B):** faster wheel, extra arms, more plot rings, veteran training, new fruit, fence, Juice Blast upgrades. Time slows while you shop.
- Space = Juice Blast (then click) · N call next wave early for bonus gold · F 2x speed · P pause · M mute
- **Planter mix (V):** once you own the planter arm, set per-fruit sliders for what it sows.
- **Play online (D on the title screen):** peer-to-peer via PeerJS. You get a permanent code (kept in your browser's storage); share it, add friends' codes, and pick a mode per friend:
  - **Co-op**: one shared base with two wheels (double the plots). One wheel is yours, the other your friend's; gold, shop, army, orders and planter mix are shared, and you fight the waves together.
  - **PvP**: two bases on one battlefield, each with its own wheel, shop, gold and army. Move your rally flag toward their base to push; destroy it to win. Passive +3 gold/s and kill bounties, no pests.
  - **Pests**: the classic duel. Each player defends their own farm and spends gold to send extra pests at the other (Q/W/E/R, unlocks at wave 2); first farm to fall loses.

  Co-op and PvP run one simulation on the challenger's machine; the other player sends actions and draws snapshots (about 16 per second), so the host has zero lag and the guest feels the connection's ping. Loads PeerJS from unpkg on demand (solo play never touches the network). To use your own broker for testing, add `?peerhost=HOST&peerport=9000` to the URL.

# Dirt Rich (the earlier farming game)

Open `dirt-rich.html`. Till, plant, water and harvest on a 28-day clock and pay the rent every 7 days or the bank takes the farm.
WASD move · SPACE use tool · 1-8 or Q/E switch tool.
