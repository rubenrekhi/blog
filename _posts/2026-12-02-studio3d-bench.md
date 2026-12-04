---
title: "Studio3D Bench"
description: "Models write code to build entire 3D scenes. I benchmarked 7 models, and you can walk through every scene yourself."
date: 2026-12-02 12:21:08 -0800
image:
  path: /assets/images/studio3d-bench/cover.jpg
  width: 3000
  height: 1200
  alt: "A rainy-night 3D diorama of a street-corner ramen stand with neon signs, red stools, a vending machine and a utility pole."
x_url: https://x.com/RubenRekhi/status/2128222959089360925
---

Over the last few months, I've been participating in Prime Intellect's RL Research Residency. I've gotten the chance to explore the world of reinforcement learning and learn what it takes to evaluate and improve models.

The first RL environment I've been building is Studio3D. The model is tasked with writing Blender code to build an entire 3D scene (a living room, city block, etc.). The focus is on making the scene function cohesively, where the relation of different objects/assets *makes sense*. For example, things rest on the ground (don't float), the couch is facing the TV, the race track closes.

This blog is going to cover the background/why, how the environment works, and how current models do on it. Every scene from the benchmark I ran [is on Hugging Face](https://huggingface.co/datasets/rubenrekhi/studio3d-bench), and I also built a [viewer where you can walk through a scene](https://huggingface.co/spaces/rubenrekhi/studio3d-viewer) in 3D and see how it scored.

{% include link-card.html url="https://huggingface.co/spaces/rubenrekhi/studio3d-viewer" title="Studio3D viewer" description="Orbit, walk through or cut open every scene from the benchmark in 3D, with its reward, renders and the judge’s verdicts." %}

## TL;DR

- Frontier models are excellent (on the current tasks). Opus 5.5 and Sonnet 5.5 score 0.95 and 0.94 out of 1.00, Kimi K3.1 Pro at 0.92, and GPT-6 Astra at 0.89.
- Smaller open models fail in ways that object-level benchmarks don't catch. Scenes are built on their side, things float, rooms that are impossible to reach.
- Even the best models are weaker on scenes that need to connect. Being able to walk through a scene is the judge's lowest score for the top 5 models.
- Qwen3.8-27b scores 0.43, and its two attempts at the same task differ by 0.31 on average. That difference is what RL learns from, making it a solid contender.
- This is a prototype with 30 tasks. Frontier models are near perfect on small scenes and only slip on the biggest ones. I plan on adding harder tasks to better evaluate frontier models, and extending the judge to things like visual detail and realism.

## Background

Before the residency, I built a 3D modelling agent as a side project and noticed the failure modes were consistent. The objects in the scenes were good but the place just didn't make sense, things were *wrong*. Like couches facing outward, or rooms having no doors, things like that.

{% include figure.html src="/assets/images/studio3d-bench/living-room-deepseek.jpg" alt="Cutaway render of a furnished living room seen from above: green sofa, armchair, floor lamp, red rug, coffee table, TV stand, bookshelf, framed pictures and a potted plant." caption="Living room built by DeepSeek V4.1 Flash (rollout 1)" width="2166" height="1520" %}

### Most research tests one object at a time

- [3DCodeBench](https://arxiv.org/abs/2606.01057): The model writes Blender code to build one target object and is scored against the reference. The authors list multi-asset scenes as future work.
- [BlenderGym](https://arxiv.org/abs/2504.01786) (CVPR 2025): Model edits an existing scene to match a goal, such as moving objects or changing the lighting. There's a known right answer.
- [SceneCraft](https://proceedings.mlr.press/v235/hu24g.html) (ICML 2024) and [Holodeck](https://arxiv.org/abs/2312.09067) (CVPR 2024): these build full scenes, but by placing ready-made 3D models from a library.
- [SceneEval](https://arxiv.org/abs/2503.14756) (WACV 2026): an evaluator that scores indoor scenes for collisions, support and whether you can walk through them.

As far as I can tell, RL is not being used to train a model to build whole 3D scenes in code without an asset library.

## Environment and Reward Design

Some background on how the environment works:

- The model runs in the Pi harness with no custom tools in a Prime sandbox with Blender installed (v4.5.11 LTS). Pi gives the model a shell and file access, and when it opens an image it sees it, so it can look at its own renders. Any agent harness would work, but one that allows image inputs (combined with a VLM) is optimal.
- The model is tasked to write a Python script that builds a scene using basic shapes. When it's done, the file gets exported as a glb file for grading.
- There are 30 handwritten tasks across 6 scene types (5 tasks per type): rooms, venues, buildings, outdoor spaces, game levels, and districts. Each task provides a brief and a list of requirements.
- The model is told it's graded on having the right objects with the right shapes, sizes and colours, placed sensibly and laid out so a person could walk through. Textures, photorealism, and polygon count don't matter (this is because the scenes are rendered on a sandbox without a GPU).

Now let's get into the important part: how a scene is graded.

{% include figure.html src="/assets/images/studio3d-bench/reward-breakdown.jpg" alt="Diagram of the reward. Reward = plausibility × agentic_judge × upright, and 0 if scene.py does not build a valid scene. Plausibility is geometry checks on the 3D file: 0.6 support + 0.2 overlap + 0.2 hygiene. The agentic judge walks through the scene: the square root of requirements × sense. Upright multiplies the whole reward by 1, or by 0.25 if the scene is on its side." width="1512" height="806" layout="wide" %}

The reward function is divided into 2 parts: *reward = plausibility \* agentic\_judge,* with an additional 75% penalty on the reward if the scene is sideways.

### Plausibility

Plausibility consists of the geometric checks that are computed directly from the scene file:

- Support (60%): How much of the scene connects to the ground through a chain of touching parts. The model names its floor object "ground" so the check knows where to start. Floating furniture counts against it.
- Overlap (20%): Duplicated or stacked parts, like four chair legs in the same spot or furniture placed inside other furniture.
- Hygiene (20%): Broken meshes, like holes or faces pointing inside out.

The weighted sum is the scene's plausibility score.

### Agentic Judge

The second half of the reward comes from an agentic judge that runs on GPT-6.1 Sol in a fresh sandbox. It gets the scene file, and a *scene* command that lets it:

- get an overview: the scene's size, outside views, cut-away side views, and floor plans
- stand anywhere and look around, or zoom in on one spot
- slice the scene open at a point to see what rests on what
- walk a route as a 1.8 m tall person and see where they get stuck
- turn the scene upright if it was built on its side

The judge's score is comprised of 2 parts, requirements and sense. \[*agentic\_judge = √(requirements \* sense)*\]

For each requirement outlined by the task, the judge answers yes, partly, or no.

After walking through the scene, the judge grades it bad, poor, fair or good on four things: objects (is each one recognizable and in proportion), structure (do walls, floors and roofs fit together as the place they should be), arrangement (are objects arranged sensibly, does everything rest on something) and circulation (could a person actually walk through it). Each grade becomes a number (bad 0, poor 0.33, fair 0.67, good 1), and sense is the average of the four.

{% include figure.html src="/assets/images/studio3d-bench/judge-consistency.jpg" alt="Table titled ‘How consistent is the judge?’: 25 scenes from four models, each graded 5 times. 16 scenes got the same sense score all 5 times, 8 moved by 0.08 (one step) and 1 moved by 0.17 (two steps); 97% of 500 grades matched the scene’s usual grade." width="2400" height="1056" layout="wide" %}

Sense is the most subjective part of the reward, so I tested how consistent the judge is. I had it grade 25 scenes from four models 5 times each. 16 of the 25 got the exact same sense score every time, 8 moved by 0.08 (the smallest step sense can take, one part moving one grade), and 1 moved by 0.17. Across all 500 grades, 97% matched the scene's usual grade, and no grade ever moved more than one step.

Before the reward runs there are also a few validity gates with a binary output, all must pass for the reward to be computed. The gates check that the scene file runs successfully within 30 mins, it exports a valid scene.glb, scene.glb opens a valid 3D file (glTF), the scene’s size is a finite number, and the scene has real geometry (at least one triangle with nonzero area).

## Benchmark Results

To see how hard the tasks are and how current models do, I ran seven models on all 30 tasks, two attempts per task. They all ran in the same harness (Pi) and the same kind of sandbox (1 CPU, 8 GB, no GPU), and the same judge graded every scene.

{% include figure.html src="/assets/images/studio3d-bench/benchmark-results.jpg" alt="Benchmark results chart, mean reward on 30 tasks with two attempts each: Opus 5.5 0.95, Sonnet 5.5 0.94, Kimi K3.1 Pro 0.92, GPT-6 Astra 0.89, DeepSeek V4.1 Flash 0.78, Qwen3.8 27B 0.43 and Qwen3.6 35B-A3B 0.14." width="2400" height="1280" layout="wide" %}

**The models fall into clear tiers.** Opus, Sonnet, Kimi, and Astra perform well. DeepSeek V4.1 Flash sits alone, then there's a big drop to Qwen3.8-27b and another drop to Qwen3.6-35b-a3b. The frontier models are close to saturating the benchmark. So at this size, the environment is good at separating tiers, but can't really rank the frontier models against each other (we need harder tasks).

**Qwen3.8-27b is inconsistent, and that's useful.** Its two attempts at the same task differ by 0.31 on average, compared with ~0.05 for the frontier models. That gap between attempts is exactly what RL learns from.

{% include figure.html src="/assets/images/studio3d-bench/results-by-model.jpg" alt="Results-by-model table for all seven models: reward, requirements met, sense and its four parts (objects, structure, arrangement, circulation), upright rate, median time per attempt and model cost per attempt." caption="Note: Agentic Judge columns for Qwen3.8 27B are graded on 56 scenes since 4 failed to build, and the judge does not run on broken scenes." width="2640" height="1304" layout="wide" %}

**Models can build objects but connecting them is the hard part.** This one is the clearest result. Frontier models get almost perfect object grades (0.99 to 1.00). Circulation, whether a person can actually walk through the scene, is their lowest grade at 0.83 to 0.86. Stairs are the clearest case. On the coastal town's stairway, in all 14 attempts, the judge's walker never made it from the harbour to the top.

**Small models fail at the basics.** Qwen3.6-35b-a3b builds 75% of its scenes on their side (Blender uses Z as up, but it builds with Y as up), and without the sideways penalty it would score 0.33 instead of 0.14. It also almost never looks at its own renders, so it never notices.

{% include figure.html src="/assets/images/studio3d-bench/reward-by-scene-type.jpg" alt="Heatmap of mean reward by model and scene type (room, building, venue, outdoor, district, level). The top four models score 0.82 to 0.99 everywhere, DeepSeek V4.1 Flash 0.67 to 0.86, and both Qwen models 0.48 or lower." caption="Mean reward by model and scene type (5 tasks × 2 attempts each)" width="2400" height="1280" layout="wide" %}

**Bigger scenes are harder.** Frontier models score 0.97 to 0.99 on single rooms but 0.82 to 0.92 on districts, and their worst tasks are the coastal town and the race track. That fits my original hunch: the more objects and places a scene has to connect, the more things go wrong.

You can look at the scenes yourself. The [Studio3D viewer](https://huggingface.co/spaces/rubenrekhi/studio3d-viewer) has every scene from the benchmark with its reward, renders and the judge's verdicts, and you can orbit it, walk through it or cut it open in 3D. All the data behind this post is in the [studio3d-bench dataset](https://huggingface.co/datasets/rubenrekhi/studio3d-bench) on Hugging Face: each attempt's reward and its parts, and every judge verdict, model call, and tool call.

## What's Next

Studio3D is a prototype with only 30 tasks, and the judge is young. The frontier models handle most of them well, being near perfect on small scenes. Where they start slipping are the big ones, which is one avenue I want to explore. The agentic judge will also likely need a rework to be able to score scenes on a massive scale reliably.

The environment also prioritizes geometry and the semantic sense I talked about earlier. Things like photorealism and detailed assets are omitted, and adding tasks and reward functions for those is planned.

I also want to thank [Sebastian](https://snimu.github.io/) ([@omouamoua](https://x.com/omouamoua)) and the team at [@PrimeIntellect](https://x.com/PrimeIntellect) for taking me on and making this possible with the feedback, support, and compute!

Thanks for making it to the end!
