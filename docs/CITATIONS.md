# Citation guide and bibliography corrections

Use [`CITATION.cff`](../CITATION.cff) for GitHub's citation metadata and [`references.bib`](../references.bib) for BibTeX. Credit the sources relevant to the experiment you actually run. Academic citations and software license notices serve different purposes; redistribution also requires retaining the applicable [third-party notices](../THIRD_PARTY_NOTICES.md).

## What to cite

| Use | Reference |
| --- | --- |
| UReWaRD experiments and results | Mohammed Taha, [project report](../report.pdf), October 31, 2025 (`taha2025ureward`) |
| Retinal-wave pretraining framework | Cappell et al., [ReWaRD, PMLR 243:76–86, 2024](https://proceedings.mlr.press/v243/cappell24a.html) (`cappell2024reward`) |
| rwave-1024 images | Benjamin Cappell, [rwave-1024 dataset, 2023](https://doi.org/10.5281/zenodo.7811860) (`cappell2023rwave1024`), in addition to the ReWaRD paper |
| Inherited training and backbone implementation | Kataoka et al., [Pre-training without Natural Images, ACCV 2020](https://github.com/hirokatsukataoka16/FractalDB-Pretrained-ResNet-PyTorch#citation) (`kataoka2020pretraining`); see the software notices for code licensing |
| SimCLR | Chen et al., [ICML 2020, PMLR 119:1597–1607](https://proceedings.mlr.press/v119/chen20j.html) (`chen2020simclr`) |
| Label Distribution Learning | Xin Geng, [IEEE TKDE 28(7):1734–1748, 2016](https://doi.org/10.1109/TKDE.2016.2545658) (`geng2016ldl`) |
| Autoencoder background | Hinton and Salakhutdinov, [Science 313:504–507, 2006](https://doi.org/10.1126/science.1127647) (`hinton2006reducing`); this is background, not a claim that UReWaRD implements that exact architecture |
| ResNet / ResNet18 | He et al., [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385) (`he2016resnet`) |
| Optional AlexNet / VGG / DenseNet / ResNeXt backbones | The corresponding entries in `references.bib` (`krizhevsky2012alexnet`, `simonyan2015vgg`, `huang2017densenet`, `xie2017resnext`) |
| AlexNet variant cited in `alex.py` | Krizhevsky, [One weird trick for parallelizing convolutional neural networks, 2014](https://arxiv.org/abs/1404.5997) (`krizhevsky2014trick`) |
| UMAP plots | McInnes, Healy, and Melville, [UMAP](https://arxiv.org/abs/1802.03426) (`mcinnes2018umap`) |
| ImageNet classification | Deng et al., [ImageNet](https://www.image-net.org/static_files/papers/imagenet_cvpr09.pdf) (`deng2009imagenet`); also identify the actual subset, provider, and split used |

## Original report bibliography

The original [`report.pdf`](../report.pdf) is preserved. The table maps every numbered reference in it to a checked bibliographic entry. Publisher-deposited Crossref metadata was used for journal references, with explicit DOI checks to distinguish similarly titled papers and preprints. PMLR supplies the ReWaRD and SimCLR proceedings metadata.

| Report reference | BibTeX key | Verified source |
| --- | --- | --- |
| [1] Cappell et al. | `cappell2024reward` | [Published proceedings entry](https://proceedings.mlr.press/v243/cappell24a.html); see year clarification below |
| [2] Chen et al. | `chen2020simclr` | [ICML proceedings entry](https://proceedings.mlr.press/v119/chen20j.html) |
| [3] Ge et al. | `ge2021retinal` | [10.1126/science.abd0830](https://doi.org/10.1126/science.abd0830) |
| [4] Geng | `geng2016ldl` | [10.1109/TKDE.2016.2545658](https://doi.org/10.1109/TKDE.2016.2545658) |
| [5] Godfrey and Swindale | `godfrey2007retinal` | [10.1371/journal.pcbi.0030245](https://doi.org/10.1371/journal.pcbi.0030245) |
| [6] Han et al. | `han2019vae` | [10.1016/j.neuroimage.2019.05.039](https://doi.org/10.1016/j.neuroimage.2019.05.039) |
| [7] Hinton and Salakhutdinov | `hinton2006reducing` | [10.1126/science.1127647](https://doi.org/10.1126/science.1127647) |
| [8] Hubel and Wiesel (1959) | `hubel1959receptive` | [10.1113/jphysiol.1959.sp006308](https://doi.org/10.1113/jphysiol.1959.sp006308) |
| [9] Hubel and Wiesel (1962) | `hubel1962receptive` | [10.1113/jphysiol.1962.sp006837](https://doi.org/10.1113/jphysiol.1962.sp006837) |
| [10] Luna et al. | `luna2024retinal` | [10.1162/netn_a_00370](https://doi.org/10.1162/netn_a_00370) |
| [11] Sullivan et al. | `sullivan2021saycam` | [10.1162/opmi_a_00039](https://doi.org/10.1162/opmi_a_00039) |
| [12] Tan et al. | `tan2025rg4ldl` | [10.1016/j.knosys.2025.113666](https://doi.org/10.1016/j.knosys.2025.113666) |
| [13] Zeng et al. | `zeng2023dcae` | [10.1016/j.bspc.2022.104440](https://doi.org/10.1016/j.bspc.2022.104440), published in 2023 |

### Corrections and scope

- **ReWaRD year and author metadata:** the workshop took place in 2023 and the [arXiv preprint](https://arxiv.org/abs/2311.17232) is from 2023. The final PMLR proceedings entry is **2024**, volume **243**, pages **76–86**. The bibliography follows PMLR, including its author spelling/order, **Chukwudi Williams Umah**; the preprint and repository use **Williams Chukwudi Umah**. These identify the same credited collaborator, not two authors.
- **SimCLR [2]:** use the complete ICML 2020 proceedings citation rather than an unqualified title/year entry.
- **RG4LDL [12]:** Tan et al. introduce a renormalization-group / restricted-Boltzmann-machine method. UReWaRD's SimCLR + k-means pseudo-label pipeline is not an implementation of RG4LDL. Treat this as related LDL literature, not as the source of that exact clustering algorithm. The current pretraining code uses hard labels, while the report describes soft cluster targets.
- **Han et al. [6] and Zeng et al. [13]:** these discuss fMRI and EEG reconstruction, respectively. They are background autoencoder literature, not evidence that the current convolutional autoencoder reproduces their specialized methods.
- **Paper versus data citation:** Godfrey and Swindale [5] describe a retinal-wave model; cite Cappell's dataset record separately when using rwave-1024 images.
- Citation checking establishes bibliographic identity, not experimental reproducibility or permission to redistribute every figure, dataset, or checkpoint. Mohammed Taha confirmed that the committed LDL sample images and clustering artifacts were generated from rwave-1024; the source attribution and data license are recorded in the third-party notices and adjacent data READMEs.
