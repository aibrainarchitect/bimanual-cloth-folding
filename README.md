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

## 3. Deformable cloth-folding simulation benchmark

I built a bimanual garment-folding simulation benchmark as a testbed for **online VLA reinforcement learning**, with deformable-cloth interactions and robot-motion dynamics. The benchmark is intended to support reproducible comparisons of folding quality, execution speed, and robot safety, including vibration-sensitive motion during faster execution.

This benchmark is **not** the source of the 25-second / 96% hardware result in Section 1. Those figures were measured during the earlier real-robot policy acceleration work.

The simulation and benchmark focus on the following evaluation dimensions:

| Evaluation dimension | Purpose |
| --- | --- |
| Deformable manipulation | Evaluate garment shape, contact interactions, and fabric displacement during bimanual folding. |
| Robot dynamics and safety | Assess motion limits and vibration-sensitive behavior when accelerating execution. |
| Task completion and quality | Distinguish completion of the folding sequence from the quality of the final garment alignment. |
| Real-time policy execution | Compare policy behavior under online inference and control timing constraints. |
| Online RL readiness | Provide a controlled environment for reward design and policy comparisons before real-robot deployment. |

The benchmark includes variations in garment placement and grasp conditions. These are evaluation scenarios, not claims of validated sim-to-real generalization.

**Simulation recording:** A full 16-second cloth-folding simulation was recorded for this benchmark. The complete MP4 is not yet present in this repository.

**[Open the 1-second upload verification clip](assets/cloth_upload_test_1s.mp4)** — this is a small technical transfer test, **not** the complete cloth-folding demo or an online RL result. The complete recording will be linked here only after its file has actually been committed.

## 4. Preparing online VLA-RL for faster, more stable folding

**Research in progress — no online RL performance gain is claimed yet.** I am preparing online reinforcement learning experiments for a vision–language–action policy, using the simulation benchmark above to study the trade-off between execution speed, fabric slip, and final fold quality.

The proposed reward combines two complementary signals:

- **Folding-stage progress:** reward progress through intermediate folding stages and distinguish meaningful advancement from a motion that stalls or loses the garment.
- **Final garment alignment error:** evaluate how closely the completed fold matches the intended configuration, beyond a binary success label.

The experiments will examine whether progress-aware rewards can reduce fabric slip and preserve alignment during higher-speed bimanual motion. Robot safety and dynamic stability are evaluation considerations alongside task success.

**Status distinction:** The 2× speedup and 96% success rate are **completed real-robot results** from policy/data/control optimization. The deformable simulation benchmark is **built**; its use for online VLA-RL policy improvement and the effect of the new reward design remain **under evaluation**.
