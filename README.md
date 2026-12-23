# Bimanual Cloth Folding

**50 s → 25 s per fold · 96% success at 2× speed**  
XYZ Brain-X · Galaxea R1 Pro Lite · Dual-arm garment manipulation

The challenge in faster folding is deciding when to slow down. Both arms can move quickly through free space, but a small jerk while holding an edge can shift the fabric and spoil the final fold.

## 1. Accelerating the folding policy on hardware

I led improvements to data sampling, policy training and control-signal filtering. The team cut the time per fold in half and achieved 96% success at the higher speed.

| Hardware result | Baseline | Optimized |
| --- | ---: | ---: |
| Time per fold | ~50 s | 25 s |
| Relative speed | 1× | 2× |
| Task success | 100% | 96% |

**Engineering summary.** In our VLASH experiments, predicting the future robot state produced overly broad motions for delicate fabric handling. We kept asynchronous inference so the robot could plan its next action while executing the current one. The team combined more efficient use of demonstrations and fewer inference samples with trajectory smoothing and adaptive velocity limits. This allowed faster travel between contacts and gentler motion while manipulating the cloth.

[Read the engineering article and see the side-by-side folding results on Medium](https://medium.com/@XYZ_Inc/breaking-the-speed-limit-in-robotic-cloth-folding-a-2x-acceleration-journey-83d8c09104b7) · XYZ Inc., August 31, 2026

## 2. Assessing the quality of completed folds

I led the design of **two methods for evaluating completed folding trials**. The central question was whether the garment retained its intended shape as execution speed increased.

A binary success label can hide differences between two completed folds. For example, one garment may lie flat while another has a bunched edge. The linked article illustrates this distinction with final-state images from both speeds. It does not publish the scoring procedures for the two methods.

## 3. Building a simulation benchmark for safety and real-time RL

I built a bimanual cloth-folding simulation and benchmark to evaluate robot safety and compare reinforcement learning policies under real-time execution constraints.

The benchmark varies the garment’s initial placement and grasp locations. Repeating those conditions across policies makes it possible to examine three questions together.

| Evaluation area | Question |
| --- | --- |
| Robot safety | Does the arm motion stay within the intended operating limits during rapid transitions? |
| Real-time performance | Can the policy deliver the next action in time to keep both arms moving smoothly? |
| Task quality | How does a faster cycle affect completion and the final shape of the garment? |

## 4. Reducing fabric slip with VLA-RL

**Experiments in progress.** I am testing whether reinforcement learning can reduce fabric slip during fast execution of a vision–language–action (VLA) policy. The reward combines two signals.

- **Stage progress** rewards advances through the folding sequence and helps distinguish a successful transfer from one that stalls after a slip.
- **Final alignment error** penalizes displacement from the intended fold, even when the robot completes the motion sequence.

The experiment asks whether the policy can preserve alignment at speed. The 25-second hardware result above comes from the earlier acceleration work. The effect of these reward signals is still under evaluation.
