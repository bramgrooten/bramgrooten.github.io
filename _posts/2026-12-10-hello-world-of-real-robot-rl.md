---
title: The Hello World of real robot RL
tags: [Research, Robotics]
style: fill
color: secondary
repo: https://github.com/bramgrooten/hello-robot-rl
description: Reinforcement learning directly on a SO-ARM101, with no simulator. What it took to get a simple reaching task to work, and everything that broke along the way.
---

<div class="gh-btn-row"><a class="gh-btn" href="{{ page.repo }}"><i class="fab fa-github"></i> Code</a></div>

I have a small robot arm at home, the open-source [SO-ARM101](https://github.com/TheRobotStudio/SO-ARM100),
and I wanted to see whether reinforcement learning could train it *directly on the hardware*.
No simulator, no sim-to-real transfer: every gradient step is paid for in real robot time.

The task is meant to be the *Hello World* of real robot RL: about as simple as robot learning gets.
A green dot appears at a random spot on a monitor,
and the arm has to point its wrist camera at it, as close and centred as possible.
It still took a week of failed runs before anything worked.
Almost none of the fixes were to the RL algorithm itself.
This post goes through the ingredients that made the difference, and the many ways the robot broke along the way.

<video class="blog-img" src="/assets/blogs/rl_so_arm101/video_working.mp4" autoplay muted loop playsinline controls></video>
<p class="text-center text-muted small">The arm successfully reaching for the dot.</p>


### The setup

- **Robot:** SO-ARM101 follower arm, driven through LeRobot [[11]](#ref-lerobot). A leader arm for teleoperation (only used to record some human demonstrations for reference, see section 3; the final RL policies are trained from scratch, with no imitation learning).
- **Camera:** one small webcam on the wrist, the only thing the policy sees besides its own joint angles.
- **Screen:** a 22" monitor showing a 5 cm dot on a grey background, at a new random position every episode.
- **Reward:** how much of the camera frame the dot fills, weighted towards the centre of the frame.
- **Algorithm:** SAC [[7]](#ref-sac) with a small conv encoder, on a laptop (M3 Max), 20 control steps per second.
- **Episode:** 10 seconds, after which the arm folds back to a fixed home pose and a new dot appears.

The task is modelled on the UR5-VisualReacher environment [[2]](#ref-ur5), which we also used for the real-robot experiments in our MaDi paper [[1]](#ref-madi).
I wanted to try to replicate the same setup for 100x cheaper (UR5 is around $30,000; the SO-101 about $300).
It is also why a good part of this post is about hardware breaking.


### Week one: a lot of nothing

The first two runs, three hours each, looked like they were learning something.
Return rose to 30-50 and then collapsed back to zero:

<img src="/assets/blogs/rl_so_arm101/blind_encoder.svg" alt="Return of the first two runs: a rise to 30-50, then a collapse to zero" class="blog-img"/>

When Claude probed the checkpoints for me, the image encoder had gone blind.
Every conv output was exactly zero, for every image.
The actions varied with the joint angles, but the camera image had no effect.
So the arm never looked for the dot at all: it had learned an open-loop sweep towards where the dot is *on average*.

From there it took six more experiments over five days to get to a policy that reliably finds the dot.
Here are the ingredients that got it there, roughly in the order we found them.


### 1. An encoder that actually sees

The fix for the blind encoder came from a few settings that we had used before in the MaDi paper [[1]](#ref-madi):

- **Delta-orthogonal initialisation** [[4]](#ref-delta-orth) instead of PyTorch's default. It was designed to let very deep vanilla CNNs train at all,
  and entered pixel-based RL through the SAC-AE code [[5]](#ref-sacae), which SVEA [[6]](#ref-svea) and MaDi build on.
  Here, 5.9x more signal reached the last conv layer at init.
- **Frame stacking** (3 frames) [[9]](#ref-dqn), since a single frame carries no motion.
- **Random-shift augmentation**, as in DrQ [[3]](#ref-drq).

Lesson one: check early that the policy's output depends on the image. Feed it a blank frame and see whether anything changes.


### 2. A reward that measures the dot, not the room

The dot started out red on a white screen, as in the UR5 setup we used for MaDi, where it worked fine.
In my attic, with a cheaper camera on the wrist and warm lamp light, both turned out to be mistakes.

<div class="row my-4">
  <div class="col-md-6 col-12"><img src="/assets/blogs/rl_so_arm101/setup_red_dot.png" alt="The first setup: a red dot on a white screen" class="img-fluid"/></div>
  <div class="col-md-6 col-12"><img src="/assets/blogs/rl_so_arm101/setup_green_dot.png" alt="The later setup: a green dot on a grey screen" class="img-fluid"/></div>
</div>
<p class="text-center text-muted small">Before and after: red on white, then green on grey. The leader arm for teleoperation is on the left.</p>

- **The reward counted the gripper.** The camera is fixed to the wrist, so the gripper's fingers sit in the bottom of every frame.
  In warm room light they fell inside the "red" colour range and scored 2.6% of the frame, *more than the dot itself*.
  The policy could earn reward pointing anywhere.

<img src="/assets/blogs/rl_so_arm101/gripper_counted_as_red.png" alt="Wrist camera frame: the pixels counted as red (magenta) are the gripper fingers, not a dot" class="blog-img"/>
<p class="text-center text-muted small">The pixels the old reward counted as "red dot" (magenta). There is no dot on the screen.</p>

- **Red is a bad colour in a lived-in room.** Under warm light, wood, skin and cardboard all fall in the red hue band.
  Over our captured frames, 100% of the bright saturated pixels were red or orange and 0% were green. So the dot became green.
- **White is a bad background.** A pure white screen blew out the camera: 38% of the frame at maximum brightness, with the dot's colour washed out. Grey fixed it.
- **Reward centring, not just seeing.** We switched to the centre-weighted reward of UR5-VisualReacher [[2]](#ref-ur5): each dot pixel counts more the closer it is to the centre of the frame.
  We rescaled it for our larger dot, so it keeps giving signal over the whole range the arm visits.


### 3. Move like a human

Before RL, I recorded 50 teleoperated demonstrations with the leader arm and trained a behaviour-cloning policy to warm-start SAC.
The warm start worked at first, but within 25 minutes nearly every episode ended on the stall guard,
the safety check that stops an episode when a servo strains against something.
The arm wasn't touching anything.

The cause: the action limit let the policy move about 1.5x faster than any human demonstration,
and servo current rises with acceleration. Fast motion looked exactly like a collision.
So we set the per-step limit based on demonstrations instead: 2.2 units per step covers 99% of human movement.

Once that and the reward were fixed, the BC warm start no longer made a difference (59.0 from scratch against 63.7 warm-started),
so we dropped it. The demos were still worth recording: they are what set the speed limit.


### 4. Action repeat: the single biggest win

With a working encoder and an honest reward, learning plateaued at a return of about 60. Two numbers said why:

- SAC's entropy temperature α had collapsed from 0.1 to 0.003, so exploration was essentially gone.
- At 20 decisions per second with small steps, random actions form a random walk whose steps cancel out.
  In five experiments, the `shoulder_lift` joint **never once lifted**.

Action repeat (or frame skip, as it is known from Atari [[9]](#ref-dqn) [[10]](#ref-frameskip)) attacks this directly: hold each action for *k* control ticks.
The per-tick speed limit stays the same, but one decision now moves the arm *k* times further,
so exploration becomes temporally extended.
The cost is that you store *k* times fewer transitions per second of robot time.
We tried repeat 2 and 4, each with two update ratios, for 4 hours each.
The update ratio is the number of gradient updates per decision: "repeat 4, 4 updates" does one update per control tick, "repeat 4, 1 update" a quarter as many.

<img src="/assets/blogs/rl_so_arm101/action_repeat.svg" alt="Return over 4 hours: repeat 2 with 2 updates reaches 107, the others 62-91, no repeat stays at 60" class="blog-img"/>

Repeat 2 beat repeat 4 at both update ratios.
Repeat 2 with one update even beat repeat 4 with four updates while doing *half* the gradient steps, so this is not about compute. It looks like no repeat is too fine-grained for exploration, and repeat 4 is too coarse. The temperature no longer collapsed either:

<img src="/assets/blogs/rl_so_arm101/alpha.svg" alt="SAC temperature over time: without repeat it falls to 0.003, with repeat 2 it stays around 0.01-0.02" class="blog-img"/>

This experiment also changed the encoder and the inputs, for all four repeat settings at once
(the dashed "before" line has neither), which brings us to the next ingredient.


### 5. Give the policy coordinates, and a sense of its body

- **Spatial softmax encoder** [[8]](#ref-spatial-softmax). Each conv channel becomes an (x, y) keypoint: 32 channels give 64 numbers.
  The reward is literally a question about *where* the dot is in the frame, so coordinates are the right thing to hand the actor.
- **Richer proprioception.** Instead of just 6 joint angles, we now give 22 numbers:
  the angles (6), the previous angles (6), the servo velocities (6) and the previous action (4).
  The action has only 4 numbers because the policy controls 4 joints: the gripper doesn't matter for reaching,
  and wrist roll only spins the camera around its own axis, so both are held still.
- **84x84 images**, as in DrQ [[3]](#ref-drq) and MaDi [[1]](#ref-madi). 128x128 cost 2.3x the replay memory for no measured gain.
  Later, 48x48 turned out to work just as well, at 9 ms per update instead of 16.

This is what the policy actually sees, at 48x48:

<img src="/assets/blogs/rl_so_arm101/wrist_view_trained.gif" alt="Three episodes from the wrist camera at 48x48: the view starts at the floor, swings up to the screen and centres the green dot" class="blog-img"/>
<p class="text-center text-muted small">Three episodes of a trained policy, from the wrist camera at the 48x48 resolution it trains on. These are successful runs with returns 195, 191 and 226; this policy averages 149. Each starts at the home pose, looking forward.</p>


### 6. The control period is a deadline

At 20 Hz each control tick has 50 ms. The environment (sending the command, reading camera and joints, computing the reward) takes about 9 ms,
and one gradient update about 16 ms. One update per tick fits easily.

The problem is action repeat. A decision at repeat 4 spans 4 ticks, 200 ms, and with 4 updates per decision it needs 4 x 16 = 64 ms of compute.
That fits in principle, but our first version did all of it *after* the environment step, as in a standard RL loop.
The environment sleeps out each tick of the repeat to hold the control rate,
so the first three ticks were spent waiting, and all 64 ms of updates landed in the ~40 ms of slack left after the last tick.
Each decision took 284 ms instead of 200: the arm was effectively running at 14 Hz, not 20.
Nothing crashes, the loop just runs late, so it's easy to miss. It cost us a whole experiment, because it confounded the repeat with the control rate.

The fix was to run the updates *inside* the repeat's ticks, right after the motor command has gone out,
in the time the loop would otherwise spend waiting for the arm to move.
This keeps everything synchronous, in a single process and thread.
UR5-VisualReacher [[2]](#ref-ur5) instead runs the learner asynchronously in a separate process, so slow updates never delay the robot;
our way is simpler, but every update has to fit in the gaps.
The runs below held 20.0 fps from start to finish.



### 7. Safety guards that don't lie

A real robot needs guards: for stalls, for overheating, for a dropped serial connection.
But guards produce false positives too, and each false positive is a lost episode or a lost night.

- **Garbled temperature reads.** The servo bus is half duplex, and corrupted packets parse as numbers.
  It reported 74 °C in the middle of readings that never otherwise went above 36 °C, which cut 3-5% of episodes short.
  Rejecting anything above 50 °C as implausible removed every false trip.
- **The serial bus drops** every now and then. The env now reconnects and carries on, instead of ending an overnight run.
- **Never release the arm mid-reach.** On every exit, including Ctrl+C and crashes, the arm first folds to its rest pose under torque.
- **The reset is the one unclamped motion.** Between episodes, a scripted move returns the arm to its home pose,
  bypassing the per-step speed limit: its speed is set only by how long we give it.
  At 1 second, it became the most violent motion of the run once policies learned to reach far.
  We use 2 seconds now, at the cost of more robot time: resets went from 8% to 16% of each run.


### 8. Measure on 100 episodes, not one

One episode's return has a standard deviation of about 70, depending on where the dot lands.
We first saved the "best" checkpoint on single evaluation episodes (since evals take up valuable time), but this mostly selected a lucky dot position of course.
Since then, the best checkpoint is the one with the highest mean over 100 most-recent training episodes. 


### The result: a policy in one hour

With everything above in place, the arm learns the task in about an hour of robot time, resets included.
We ran each seed for 100,000 control steps (about 1.8 hours), but the curves flatten out after the first hour:

<img src="/assets/blogs/rl_so_arm101/two_hours.svg" alt="Five training runs: return climbs from near 0 to 60-175 within the first hour, mean about 115" class="blog-img"/>
<p class="text-center text-muted small">Five seeds on the repaired arm, from scratch. The mean (black) reaches about 115 after one hour.</p>


That short loop is what makes this a good Hello World: you can change something in the morning and know whether it helped before lunch.


### Everything that broke

A 3D-printed arm running RL for many hours a day does not stay the same arm.
Over three months, seven things went wrong with ours. Here is each one, and what we did about it.

**1. The arm tore its own gripper off (6 Sep).**
The wrist camera's cable got caught behind the clamps that hold the arm to the table.
On the next big move the cable pulled, and the gripper came off with the camera still attached.

<img src="/assets/blogs/rl_so_arm101/gripper_fell_off.jpg" alt="The arm on the table without its gripper; the gripper and wrist camera lie on the floor at the end of the cable" class="blog-img"/>

*Fix:* the gripper went back on, and a poster tube now stands underneath the table around the clamps,
so the cable can't slip behind them anymore.
I also added a cheap security camera, so I can check on the robot from my phone when I'm away.

<div class="col-md-6 col-12 mx-auto my-4">
<img src="/assets/blogs/rl_so_arm101/safety_setup.jpg" alt="The setup with a yellow poster tube next to the table as a cable guide, and a small security camera on the desk" class="img-fluid"/>
</div>
<p class="text-center text-muted small">The poster tube (yellow) keeps the camera cable away from the clamps. The security camera is in the front left.</p>

**2. The `shoulder_lift` horn tore off (12 Sep).**
This happened in the middle of collecting a dataset. The printed parts around it were already cracked,
so rather than take the joint apart, we put the horn back on as it was.
It ended up about 207 degrees from its old position, outside the range the arm was calibrated for.
*Fix:* recalibrate and record a new home pose. Because the camera now starts each episode from a slightly different view,
we restarted the seed count and never compared results across this line.

**3. It tore off again (17 Sep).**
This time the logs saw it coming: "bus dropped" errors, where a servo doesn't answer, had been rising since the evening before.
*Fix:* reattached on the same tooth, so the calibration still held.
Since then we count bus drops on every run. Zero or one is normal; a rising count means something is loose.

**4. The elbow got stuck (around 19 Sep).**
No error, no stall: the elbow servo simply stopped extending, because of static friction it could no longer overcome.
Training curves only hinted at it. We found it by replaying a known-good policy:
29 return per episode, against 149 a week earlier, with the elbow barely moving.
*Fix:* a patch, not a repair. We raised the servo's minimum startup force, which got the joint moving again.
We also added a script that sweeps the lift and elbow joints during every rest between runs, to catch this early.

**5. A worn gearbox (23 Oct).**
The `shoulder_lift` servo started to sound rough.
*Fix:* replaced it with a spare servo and recalibrated. The known-good policy replayed fine afterwards.

**6. The elbow gearbox stripped (9 Nov).**
The elbow's peak load had been rising over the previous runs: the share of episodes hitting the load threshold went from 0% to 55% to 81%.
Then the gears stripped mid-run.
*Fix:* I didn't have any spare servos available, but the gripper servo isn't used for reaching, so I moved it into the elbow and put the broken one in the gripper slot.
We also added a soft limit for the elbow joint, a few units before it folds into the upper arm.

**7. The table edge (13 Nov).**
This one was the policy's fault. A stretched-out arm learned to swing far enough sideways to hit the edge of the table, loudly.
*Fix:* soft limits on `shoulder_pan`, measured by hand at the points where the arm would go beyond the table edge.

Not every failure is the robot's: once, a ceiling lamp broke in the middle of a run and dimmed the room, so we had to redo those runs.

What made this manageable:

- **Every run is tagged with the hardware state it ran on**, and returns from different states are never compared.
- **A known-good policy to replay** is the best hardware test there is. Training curves are too noisy to tell "bad seed" from "bad elbow".
- **Watch the trends, not just the limits.** Rising bus drops and rising peak loads gave warning before two of these failures.


### Takeaways


1. **Most of the wins were in the environment**: the reward, the colours, the speed limit, the guards.
2. **Action repeat** gave the single biggest improvement, by making exploration actually go somewhere.
3. **Expect the hardware to break**, and keep a known-good policy around to tell when it has.

I would recommend giving this "Hello World of real robot RL" a try to anyone who wants to get into robot learning.


<div class="gh-card-row">
<a class="gh-card" href="{{ page.repo }}">
  <i class="fab fa-github"></i>
  <span>
    <span class="gh-card-title">{{ page.repo | remove: "https://github.com/" }}</span>
    <span class="gh-card-sub">All the code to train your own SO-ARM101 with RL</span>
  </span>
</a>
</div>


### References

<ol class="small">
<li id="ref-madi">B. Grooten et al. <a href="https://arxiv.org/abs/2312.15339">MaDi: Learning to Mask Distractions for Generalization in Visual Deep Reinforcement Learning</a>. AAMAS, 2024.</li>
<li id="ref-ur5">Y. Yuan and A. R. Mahmood. <a href="https://arxiv.org/abs/2203.12759">Asynchronous Reinforcement Learning for Real-Time Control of Physical Robots</a>. ICRA, 2022.</li>
<li id="ref-drq">I. Kostrikov, D. Yarats and R. Fergus. <a href="https://arxiv.org/abs/2004.13649">Image Augmentation Is All You Need: Regularizing Deep Reinforcement Learning from Pixels</a>. ICLR, 2021.</li>
<li id="ref-delta-orth">L. Xiao, Y. Bahri, J. Sohl-Dickstein, S. S. Schoenholz and J. Pennington. <a href="https://arxiv.org/abs/1806.05393">Dynamical Isometry and a Mean Field Theory of CNNs: How to Train 10,000-Layer Vanilla Convolutional Neural Networks</a>. ICML, 2018.</li>
<li id="ref-sacae">D. Yarats, A. Zhang, I. Kostrikov, B. Amos, J. Pineau and R. Fergus. <a href="https://arxiv.org/abs/1910.01741">Improving Sample Efficiency in Model-Free Reinforcement Learning from Images</a>. AAAI, 2021.</li>
<li id="ref-svea">N. Hansen, H. Su and X. Wang. <a href="https://arxiv.org/abs/2107.00644">Stabilizing Deep Q-Learning with ConvNets and Vision Transformers under Data Augmentation</a>. NeurIPS, 2021.</li>
<li id="ref-sac">T. Haarnoja, A. Zhou, P. Abbeel and S. Levine. <a href="https://arxiv.org/abs/1801.01290">Soft Actor-Critic: Off-Policy Maximum Entropy Deep Reinforcement Learning with a Stochastic Actor</a>. ICML, 2018.</li>
<li id="ref-spatial-softmax">S. Levine, C. Finn, T. Darrell and P. Abbeel. <a href="https://jmlr.org/papers/v17/15-522.html">End-to-End Training of Deep Visuomotor Policies</a>. JMLR, 2016.</li>
<li id="ref-dqn">V. Mnih et al. <a href="https://www.nature.com/articles/nature14236">Human-level control through deep reinforcement learning</a>. Nature, 2015.</li>
<li id="ref-frameskip">A. Braylan, M. Hollenbeck, E. Meyerson and R. Miikkulainen. <a href="https://cdn.aaai.org/ocs/ws/ws0098/10156-45978-1-PB.pdf">Frame Skip Is a Powerful Parameter for Learning to Play Atari</a>. AAAI Workshop on Learning for General Competency in Video Games, 2015.</li>
<li id="ref-lerobot">R. Cadene et al. <a href="https://arxiv.org/abs/2602.22818">LeRobot: An Open-Source Library for End-to-End Robot Learning</a>. ICLR, 2026.</li>
</ol>
