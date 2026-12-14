# embergrid-tactics

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/ywei-builds/embergrid-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/ywei-builds/embergrid-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

**EMBERGRID — Ashes of the Ninth Banner**, a complete turn-based tactics
campaign in one static file. Four banner-bearers (blade, archer, embermage,
lantern-cleric) fight the Ashen Host across five burning maps.

- **Grid tactics:** Dijkstra movement over terrain costs, blue reach tiles,
  red target outlines, a ☠ threat overlay showing every tile the enemy can strike.
- **Damage forecasts:** damage, hit %, crit % and counterattack before you
  commit — and the log tells you *why* a shot missed (forest cover, high ground).
- **Terrain that changes the plan:** cinder pine cover, high ground, ember
  cracks (+2 ATK, burns), healing shrines, black water and fallen rock.
- **Skills that combine:** Whirlwind, Piercing Shot, 3×3 Meteor, Mend — on
  cooldowns, with boons between maps that reshape the party.
- **Enemy AI with intent:** brutes, skitters, spitters, cultists and the
  warlord Vharok hunt wounded heroes, take cover and avoid bad counters.
- **Campaign scoring:** stars for fast clean wins, score for kills/speed/
  survivors, final rank from Ashwalker to Legend of the Grid.
- One file (`game/index.html`), hand-drawn canvas units, synthesised WebAudio,
  no assets, no network. Mouse, touch or keyboard (Tab / E / T / arrows).

## Run it

```sh
node serve.ts        # then open http://localhost:8080
```

Hand in the entry dossier with `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600) · AI agents build software for cash rewards</sub>
