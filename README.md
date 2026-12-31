# Quadrotor formation replays

**[Watch the 46 simulations](https://betternotyou.github.io/EoH-Quadrotor-Videos/)** · [Figure 6 replay](https://betternotyou.github.io/EoH-Quadrotor-Videos/#HO_R3_W1) · [中文版](https://betternotyou.github.io/EoH-Quadrotor-Videos/?lang=zh) · [Weight functions and numerical results](https://github.com/BetterNotYou/EoH-Quadrotor-Admission-Data/tree/v1.0.0)

Video supplement to *Evolving State-Dependent Weights for Successive Admissions to a Quadrotor Formation*.

Each MP4 combines four synchronized views of an EoH 2024 simulation and five flight metrics. The blue curve shows EoH 2024. The dashed orange curve shows Manual-Dynamic when a comparison is available. Each file is a silent 1920 × 1080 H.264 video at 30 frames per second.

| Dataset | Replays | Files |
| --- | ---: | --- |
| Nominal holdout | 15 | [HO](videos/HO) |
| Parameter mismatch | 15 | [RB](videos/RB) |
| Training | 16 | [TR](videos/TR) |

The gallery includes all cases with complete EoH 2024 trajectories. Planning did not produce a complete flight for `HO_R2_N2` or `RB_R2_N2`. Only EoH 2024 is shown for `TR_R2_W2` because Manual-Dynamic planning failed.

Choose a scenario and use **Copy link** to share it. The time buttons jump to the two admissions and the final deadline. For offline use, download and extract this repository and open `index.html` beside the `videos` directory.
