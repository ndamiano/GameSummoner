# Ideas for later

Changes that look right but don't pay for their complexity yet. Each says what it buys and what
would make it worth doing.

## Boot the llm box while decide runs

A build's first llm job waits behind its decide job, so the llm box only starts booting once the
design decisions are in. Starting it when the decide job is enqueued overlaps the two boots: about
140 s of decide (125 s of it EC2 boot) against about 240 s of llm boot, so roughly two minutes off
the start of every cold build. Needs the scaler to start a queue's box on another queue's job.

Worth it when cold starts are a visible share of build time to paying users.

## `local_gpu auto` keeps the llm leg through a long gap

`auto` releases the card when the held queue has been empty for `IDLE_TICKS` polls (6 s), even when
nothing else wants it. A build turn that runs long, such as a compaction or the gates after the
last step, empties the llm queue past that window, and the next turn pays a ~40 s Basalt reload.
Holding the card until another queue has work or `--idle-exit` fires removes it.

Worth it when local builds hit it more than the twice in 77 steps measured on 2026-10-18.

## Referral credits

A person shares a referral link; when someone signs up through it, both get double credits on the
new person's next purchase. It turns existing users into the acquisition channel without giving
away free builds, since the bonus only lands on money actually spent.

Worth it once there are paying customers to do the referring.

## A game-playing model behind the play gate

The play gate already plays each green build. The gate model looks at a screenshot, picks one key,
hold or click, and the gate checks the documented inputs do something. That is up to ten
reasoning calls with images plus a verdict call, repeated after each fix round, and the game keeps
running while the model thinks. A model trained to read frames and emit keyboard and mouse actions
could drive the same session faster and on fresh frames. Gamer (miHoYo, arXiv 2611.18397,
github.com/RainBowLuoCS/Gamer) is a candidate. Its Streaming-vLLM serving reuses the KV cache
across frames for about 20x lower per-step latency than its own baseline. Since pods bill per second, a cheaper gate leaves more of a build's time for
improving the game, and a faster driver could play further than one input per turn. Its action
format, mouse delta plus per-33 ms key states, and its environment-verified rewards would carry
over to whatever drives the gate, and to training a better driver.

Gamer's instruction-tuned and RL models are not public, and Streaming-vLLM is "coming soon". What is
public is GameScaling (arXiv 2610.28698, Apache-2.0): continued pre-training checkpoints on Qwen3.5,
0.8B to 27B. They take the game's rules and key bindings in the system prompt and play. They do not
judge, so the gate's verdict stays with another model. Lab: `labs/gamescaling-play`.

Worth it when one GameScaling checkpoint, run once on the 5090 against a green build, exercises the
documented inputs as well as the current gate model does on the same build, in less GPU time.

## Model-written code in a container that holds nothing

A build's python programs and the gates' headless browser run inside the one `app` container,
beside `.env`, `auth.db`, `platform.db` and every customer's runs. The python is confined by
Landlock and seccomp to its own game folder, with a scrubbed environment (checked on prod
2026-11-17: Landlock ABI 4, kernel 6.8, container unprivileged, no added capabilities). The gates'
Chromium aborts every request that leaves the local page, but Playwright launches it without
Chromium's own sandbox. Either one is a single wall: a kernel or browser escape lands in the
container that has everything.

A second container would run the programs and the gates with only the runs volume mounted, no
`.env`, no databases and no network, and the app would reach it over a socket. The local worker
split of 2026-09-17 is most of the shape.

Worth it when strangers' prompts arrive in numbers that make a targeted escape plausible, or when
anything else forces the app and the build loop apart.
