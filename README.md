<p align="center">
  <img src="assets/favicon.svg" alt="Logo" width="70">
  <h1 align="center">TTT-Drive: Test-Time Scene Memory for Feed-Forward Dynamic Urban Reconstruction</h1>
  <p align="center">
    <a href="https://github.com/dc-walker">Duochao Shi</a>
    ·
    <a href="https://lhmd.top/">Weijie Wang</a>
    ·
    <a href="https://donydchen.github.io/">Donny Y. Chen</a>
    ·
    <a href="https://openreview.net/profile?id=~Huanyi_Zheng1">Huanyi Zheng</a>
    <br>
    <a href="https://jwbian.net/">Jia-Wang Bian</a>
    ·
    <a href="https://bohanzhuang.github.io/">Bohan Zhuang</a>
    ·
    <a href="https://stan-haochen.github.io/">Hao Chen</a>
    ·
    <a href="https://cshen.github.io/">Chunhua Shen</a>
  </p>
  <h3 align="center"><a href="https://arxiv.org/abs/2612.04347">Paper</a> | <a href="https://aim-uofa.github.io/TTT-Drive/">Project Page</a></h3>
  <div align="center"></div>
</p>
<p align="center">
  <a href="">
    <img src="assets/teaser.png" alt="Teaser" width="100%">
  </a>
</p>

<p align="center">
We introduce <strong>TTT-Drive</strong>, a local-to-global test-time scene memory framework for feed-forward dynamic urban reconstruction from long multi-camera driving sequences without global spatiotemporal attention or per-scene optimization.
</p>

## Method
<p align="center">
  <a href="">
    <img src="assets/pipeline.png" alt="Pipeline" width="100%">
  </a>
</p>
<strong>Overview of TTT-Drive.</strong>
Synchronized views first exchange complementary spatial evidence within each timestep before updating a scene-specific TTT fast-weight memory. Source-view queries then read from the adapted memory to decode 3D Gaussian primitives, while static and dynamic Gaussians are separated and dynamic instances are propagated across time with lightweight object-motion cues.

## TODOs
- [ ] Release Code.
- [ ] Release Model Checkpoints.

## Citation
If you find our work useful for your research, please consider citing us:

```bibtex
@article{shi2026tttdrive,
  title   = {TTT-Drive: Test-Time Scene Memory for Feed-Forward Dynamic Urban Reconstruction},
  author  = {Shi, Duochao and Wang, Weijie and Chen, Donny Y. and Zheng, Huanyi and Bian, Jia-Wang and Zhuang, Bohan and Chen, Hao and Shen, Chunhua},
  journal = {arXiv preprint arXiv:2612.04347},
  year    = {2026}
}
```

## Contact
If you have any questions, please create an issue on this repository or contact at
dcshi@zju.edu.cn

## Acknowledgements

This project is developed with several fantastic repos: [tttLRM](https://github.com/cwchenwang/tttLRM), [LongLRM](https://github.com/arthurhero/Long-LRM) and [LaCT](https://github.com/a1600012888/LaCT). We thank the original authors for their excellent work.
