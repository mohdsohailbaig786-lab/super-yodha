# Super Yodha — Sunset Duel

An original, mobile-first 2D sword duel. Version 1 is deliberately one polished playable slice: **Raahi**, a katana swordsman, versus **Azar**, a martial artist, in a ruined sunset arena. First to win two rounds wins the match.

## Play

https://mohdsohailbaig786-lab.github.io/super-yodha/

- Phone: large **Slash**, **Dodge**, and hold-to-**Block** buttons.
- Keyboard: **J / Space / Up** slash; **K / Left** dodge; hold **L / Right / Down** block. **Escape** pauses.
- Read Azar's yellow normal-attack and red heavy-attack warnings. Dodge heavy attacks and punish recovery with a slash. A held block reduces damage but does not make the player invulnerable.
- **Shuru karo** starts; **Naya muqabla** replays; **Waqfa** pauses. Sound starts only after a gesture and can be muted.

## Slice features

- Portrait 9:16 stage, desktop keyboard support and thumb-sized touch controls.
- Procedural cel-shaded original fighters, layered drifting sunset scenery, stone ruins and dust motes.
- Idle, advancing attack, sword anticipation/follow-through, dodge roll, block, recoil and KO poses.
- Hit sparks, attack streaks, short hit freeze, camera shake/zoom, health bars, round intros and combo feedback.
- Original synthesized WebAudio music and sound effects; no downloaded audio, art, fonts, libraries or frameworks.
- Pause on losing focus, reduced camera motion when the browser requests reduced motion, and a local best-combo record.
- One self-contained index.html. No build step: open it locally or serve it as a static page. No analytics or network requests from the game.

## Skill-guided design decisions

Catalog reviewed: [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills).

The following SKILL.md guidance informed the implementation; the game is original, not an imported engine template:

- [Phaser scenes](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/web/phaser-scenes/SKILL.md) and [Phaser physics](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/web/phaser-physics/SKILL.md): explicit title/round/fight/KO/result states, simple combat hit timing and clean round resets.
- [PixiJS rendering](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/web/pixijs-rendering/SKILL.md): keep drawing lightweight and separate screen UI from the animated world. Canvas is sufficient for this small scene; no renderer dependency is needed.
- [three.js fundamentals](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/web/threejs-fundamentals/SKILL.md), [animation](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/web/threejs-animation/SKILL.md), [shaders](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/web/threejs-shaders/SKILL.md), and [performance](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/web/threejs-performance/SKILL.md): time-based transforms and constrained rendering work, without bringing a 3D renderer into a 2D duel. glTF loading was reviewed but is unnecessary because the art is procedural.
- [Game feel / juice](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/game-design/game-feel-juice/SKILL.md): anticipation, impact and recovery are distinct; hits combine recoil, sparks, audio, brief freeze and decaying shake/zoom. Reduced-motion users do not receive camera shake/zoom.
- [Game UI/UX](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/game-design/game-ui-ux/SKILL.md): consistent teal/amber palette, clear health and rounds, large controls, clear start/replay/pause actions.
- [Game audio](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/game-design/game-audio/SKILL.md): short procedural cues, low-volume looping melody, gesture-unlocked audio and mute.
- [AI behavior](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/game-design/game-ai-behavior/SKILL.md): readable windup / attack / recovery states and a predictable two-normal / one-heavy pattern. Repeated player hits cannot cancel the AI's telegraph forever.
- [Input handling](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/game-design/input-handling/SKILL.md): common action mapping for touch and keyboard, pointer capture/cancel, held block, short cooldown input buffer and focus-loss safety.
- [Godot animation](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/godot/godot-animation/SKILL.md) and [Unity animation](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/unity/unity-animation/SKILL.md): state-driven poses and transition timing translated into procedural canvas animation, not engine APIs.
- [Game loop](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/workflows/game-loop/SKILL.md), [prototype fast](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/workflows/prototype-fast/SKILL.md), and [game visuals](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/game-design/game-visuals/SKILL.md): keep one complete loop, playtest, tune and maintain coherent procedural art.

Performance choices: fixed 450×800 canvas backing size, requestAnimationFrame, clamped frame delta, capped particles (100), short-lived oscillator nodes and no asset downloads. A phone-sized browser preview was checked; physical Android hardware performance and perceived audio quality still require device testing.

## Deliberately not included

More levels, additional fighters, upgrades and story mode are reserved for later versions. No multiplayer, account system or external service is included.
