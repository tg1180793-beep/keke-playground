# KEKE Playground

**A tiny desk robot's virtual twin, made by a high school student in Korea with AI and vibe coding.**

### [▶ Play it in your browser](https://tg1180793-beep.github.io/keke-playground/)

![KEKE on a giant desk, next to a phone, dice and a parkour course](docs/screenshot.png)

## Hi, I'm the person behind KEKE

I'm a student at a regular (non-specialized) high school in South Korea. I'm not a trained programmer. I'm building **KEKE**, a real desk robot with a screen for a face, and I'm doing most of the coding by describing what I want to AI and iterating on what it gives me. People call this *vibe coding*.

This repo is KEKE's **virtual twin**: a small 3D world where you can drive KEKE around my desk before the real one can even nod its head.

## What you can do

| | Keyboard | Phone |
|---|---|---|
| Move | `WASD` / arrow keys | left joystick |
| Jump | `Space` | Jump button |
| Change face | `1`–`5` (Calm, Happy, Thinking, Wow, Sleepy) | face buttons |
| Look around | drag the mouse | drag the screen |

- **Parkour**: climb books, floating keycaps, a mug, a ruler and a moving sticky note to the top shelf. Collect 5 stars and beat your best time.
- **Push puzzle**: push the 3 dice onto the yellow sticky note.
- **Say hi**: walk up to the giant phone.

## How it was made

- One `index.html` file, no build step. Open it and it runs.
- 3D with [three.js](https://threejs.org/) loaded from a CDN.
- KEKE's look comes from the real robot: white printed body, charcoal screen bezel, mint vertical-bar eyes.
- Written together with an AI assistant (Claude). I described the world, played it, and asked for changes until it felt right.

## The real KEKE

| Phase | What KEKE can do after it |
|---|---|
| 1. Body | 3D printed head and body |
| 2. Face | ESP32-S3 + 1.9" LCD shows blinking eyes and expressions |
| 3. Motion | Two micro servos to nod and turn its head |
| 4. Voice | Mic + speaker, talks back using an AI service |

The five faces in this playground are the same ones I'm planning for the real screen.

## I'd love your advice

I'm sharing this because I want honest direction from people who have been here before. If you have a minute, please comment on the **[Advice wanted](https://github.com/tg1180793-beep/keke-playground/issues/1)** issue or open a new one:

1. **Learning path**: as a high schooler who builds with AI, what should I actually learn myself so I'm not just copying? Which fundamentals mattered most for you?
2. **The robot**: ESP32-S3 face, then servos, then voice. Is that a sensible order? What would you change?
3. **This playground**: what would make it more fun, or more useful as a "digital twin" of a real robot?
4. **Sharing the journey**: how would you document a project like this so it helps others?

Kind, blunt, short, long: all welcome.

## Follow the build

Weekly progress, prints, fails and first blinks: **[Instagram @kekeke.studio](https://www.instagram.com/kekeke.studio/)**

## Run it locally

```bash
git clone https://github.com/tg1180793-beep/keke-playground.git
cd keke-playground
python3 -m http.server 8000   # then open http://localhost:8000
```

Ideas and pull requests are welcome. Easy places to start: new faces in `drawFace()`, new platforms in the parkour section, sound effects.

## License

[MIT](LICENSE)
