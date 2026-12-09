<div align="center">

# MetroMesh

### City Mesh Generation from Sparse Aerial Views<br>via Geometry-Anchored Masked Voxel Completion

[![Project Page](https://img.shields.io/badge/Project-Page-0F9F8F)](https://metro-mesh.github.io/)
[![arXiv](https://img.shields.io/badge/arXiv-2612.13005-b31b1b)](https://arxiv.org/abs/2612.13005)
[![Paper PDF](https://img.shields.io/badge/Paper-PDF-4B575E)](https://arxiv.org/pdf/2612.13005)
[![Full Video](https://img.shields.io/badge/Full-Video-4B575E)](https://raw.githubusercontent.com/naver-ai/metro-mesh/main/assets/MetroMesh_Final_With_Results.mp4)

[Minkyung Kwon](https://mkxdxdxd.github.io/)<sup>1\*</sup>,
[Youngjin Shin](https://jaden-shin-1214.github.io/)<sup>1</sup>,
[Jooho Son](https://personal-website-rho-two-13.vercel.app/)<sup>1</sup>,
[Sangoh Kim](https://sangohkim.github.io/)<sup>1</sup>,
[Seungryong Kim](https://cvlab.kaist.ac.kr/members/faculty)<sup>1</sup>,
[Jin-Hwa Kim](https://wityworks.com/)<sup>2,3†</sup>

<sup>1</sup>KAIST AI &nbsp;&nbsp; <sup>2</sup>NAVER AI Lab &nbsp;&nbsp; <sup>3</sup>SNU AIIS

<sup>\*</sup>Work done during an internship at NAVER AI Lab &nbsp;&nbsp; <sup>†</sup>Corresponding author

</div>

<div align="center">
  <a href="https://raw.githubusercontent.com/naver-ai/metro-mesh/main/assets/MetroMesh_Final_With_Results.mp4"><img src="assets/teaser.gif" alt="Animated preview of MetroMesh. Open the full results video." width="100%"></a>
</div>

MetroMesh generates textured city meshes from sparse aerial views. It divides a city into overlapping chunks of a fixed metric size and predicts voxel occupancy for each chunk. Through Masked Voxel Completion, the model learns to recover masked voxel tokens from unmasked ones and fill in unobserved regions behind tall buildings. It then generates a textured mesh within the occupied voxels and assembles the chunks into a complete city mesh.

With extremely sparse views, MetroMesh reduces Chamfer distance by 26–66% across three benchmarks, measured against the strongest baseline for each city. Explore the [mesh flythroughs](https://metro-mesh.github.io/#flythroughs) and [side-by-side comparisons](https://metro-mesh.github.io/#comparison).

## News

- **2026.12** — The MetroMesh paper is available on [arXiv](https://arxiv.org/abs/2612.13005).
- **2026.12** — The [project page](https://metro-mesh.github.io/) is live with a video overview and interactive mesh results.

## Code

We're preparing the MetroMesh code for release. If you're interested in the project, give it a star and stay tuned!

## Related projects

- [Seoul World Model](https://seoul-world-model.github.io/) generates videos of Seoul from street-view images.
- [Seoul World Model 2](https://seoul-world-model-2.github.io/) simulates Seoul from both street-level and aerial perspectives.
- [Seoul Drive Model](https://seoul-drive-model.github.io/) combines traffic simulation and video generation for programmable driving scenarios in Seoul.

## License

The MetroMesh code will be released under the [Apache License 2.0](LICENSE).

## Acknowledgements

We would like to sincerely thank everyone at NAVER AI Lab who contributed their time, expertise, and feedback throughout this work. We are grateful to Geonmo Gu and Junho Kim for setting up the infrastructure. We also thank Hye Kyung Byun and ByoungSuk Ji for their guidance on the use of map data and metadata. Their support and collaboration are greatly appreciated.
