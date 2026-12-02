# UReWaRD

**Unsupervised representation learning from simulated retinal waves.**

UReWaRD investigates whether neural networks can learn useful visual features before seeing natural images, inspired by spontaneous retinal activity during prenatal development. It extends [ReWaRD](https://github.com/BennyCa/ReWaRD) by Benjamin Cappell and collaborators with three pretraining approaches: **Autoencoder**, **SimCLR**, and **Label Distribution Learning (LDL)**.

The experiments use a ResNet18 backbone pretrained on **rwave-1024**, followed by image classification on an ImageNet1k subset. The repository includes pretraining, clustering, downstream training, and checkpoint visualization scripts.

Read the [project report](report.pdf), *Retinal Waves for Pre-Training Artificial Neural Networks Mimicking Real Prenatal Development Using Unsupervised Learning Techniques*, by Mohammed Taha (October 31, 2025), for the methodology, figures, and discussion.

## Research overview

| Approach | Pretraining signal | Observations in the report |
| --- | --- | --- |
| Autoencoder | Reconstruct retinal wave images using mean squared error | Broad, low-frequency, blob-like filters |
| SimCLR | Match two augmented views of each image using NT-Xent contrastive loss | Gabor-like, orientation-selective filters |
| LDL | Learn from cluster targets derived from SimCLR representations | Spatially selective filters with smoother transitions |

```text
Retinal wave images ──┬── Autoencoder pretraining ─────────────────┐
                     └── SimCLR pretraining ──┬───────────────────┤
                                             └── Clustering      │
                                                 └── LDL training┤
                                                                 ▼
                                               Downstream classification
                                               and filter visualization
```

### Reported results

Final validation results after 250 epochs of downstream training, reproduced from Table 1 of the [report](report.pdf#page=6). Accuracies are expressed as percentages.

| Initialization | Validation loss ↓ | Top-1 accuracy ↑ | Top-5 accuracy ↑ |
| --- | ---: | ---: | ---: |
| Autoencoder | **3.488496** | 37.10% | **61.38%** |
| SimCLR | 3.510611 | **37.35%** | 60.87% |
| LDL | 3.497842 | 35.92% | 58.53% |
| Baseline (no pretraining) | 3.525160 | 35.39% | 58.52% |

SimCLR improves Top-1 accuracy by 1.96 percentage points over the baseline; the Autoencoder has the highest Top-5 accuracy. These are results for the report's ImageNet1k subset experiment, not full ImageNet benchmark results or a fresh evaluation of this checkout.

## Repository layout

| Directory / file | Purpose |
| --- | --- |
| [`Autoencoder/Pretraining/`](Autoencoder/Pretraining/) | Train the reconstruction model |
| [`SimCLR/Pretraining/`](SimCLR/Pretraining/) | Train the contrastive encoder and projection head |
| [`LDL/Pretraining/`](LDL/Pretraining/) | Generate cluster labels from SimCLR embeddings and train on them |
| `Autoencoder/Visualization/`, `SimCLR/Visualization/`, `LDL/Visualization/` | Plot checkpoint histories and convolutional filters; some scripts also render model graphs |
| [`Finetuning/Training/`](Finetuning/Training/) | Train downstream classifiers and record Top-1 / Top-5 accuracy |
| [`Finetuning/Evaluation/`](Finetuning/Evaluation/) | Evaluate downstream checkpoints and visualize results |
| [`environment.yml`](environment.yml), [`requirements.txt`](requirements.txt) | Original environment exports |
| [`report.pdf`](report.pdf) | Research report |

## Setup

Clone the repository:

```bash
git clone https://github.com/mohamyt/UReWaRD.git
cd UReWaRD
```

The original environment uses **Python 3.8.19**, **PyTorch 2.3.1**, **torchvision 0.18.1**, and **CUDA 12.1**. A compatible NVIDIA GPU is the closest match to that environment.

`environment.yml` contains Windows-specific build pins and an absolute `prefix`; `requirements.txt` contains local `file:///...` references. Treat these files as environment records rather than portable installers. On a matching Windows setup, remove or update the `prefix` before attempting:

```bash
conda env create -f environment.yml
conda activate ML
```

For a smaller starting environment, install the core dependencies directly. The following commands target the recorded Python and PyTorch versions; this alternative has not been validated end to end:

```bash
conda create -n ureward python=3.8.19 pip
conda activate ureward
python -m pip install torch==2.3.1 torchvision==0.18.1 --index-url https://download.pytorch.org/whl/cu121
python -m pip install numpy==1.24.3 scipy==1.10.1 matplotlib==3.7.2 pillow==10.3.0 opencv-python==4.9.0.80 lmdb==1.4.1 h5py==3.11.0 scikit-learn==1.3.2 umap-learn==0.5.7 tqdm==4.66.4 torchview==0.2.7 graphviz==0.20.3
```

Model graph rendering also requires the Graphviz system executable (`dot`) on `PATH`.

## Data and checkpoints

The full pretraining and downstream datasets and trained model checkpoints are not included. The small sample images and clustering artifacts under `LDL/` do not replace them.

- **Retinal waves:** obtain [rwave-1024 from Zenodo](https://doi.org/10.5281/zenodo.7811860), by Benjamin Cappell (2023), released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cite the dataset record as well as ReWaRD and indicate changes to redistributed derived data. The report describes 1,024 generative classes with 1,000 images each. Autoencoder and SimCLR pretraining do not use those class labels.
- **Data generation and preparation:** see the [upstream ReWaRD pipeline](https://github.com/BennyCa/ReWaRD#structure). Check that the prepared data matches the loaders below; downloading an archive alone does not configure UReWaRD.
- **Downstream classification:** supply your own ImageNet1k subset in `ImageFolder` format, with corresponding `train/<class>/...` and `val/<class>/...` directories. Keep class names consistent between splits.
- **Checkpoints:** train the relevant model or supply a compatible checkpoint. Checkpoint architecture, projection dimension, and class count must match the configuration. Upstream ReWaRD weights are not automatically interchangeable with UReWaRD weights.

The LMDB loaders expect these value formats:

| Stage | LMDB value |
| --- | --- |
| Autoencoder / SimCLR | Encoded image bytes, decodable by OpenCV |
| LDL | A 4-byte little-endian unsigned cluster label followed by encoded image bytes |

Do not pass the labeled LDL database to an unlabeled image loader. Every entry enumerated by these loaders must be an image record, without unrelated metadata entries.

## Optical flow dataset and pretrained models

The [Zenodo record for *Learning Optical Flow from Retinal Waves*](https://zenodo.org/records/24749338) accompanies the study *Learning Optical Flow from Retinal Waves*. The `images.zip` archive contains approximately 2 million frames (256 × 256 pixels) grouped into about 40,000 sequences of simulated wave activity in the developing retina. The `pretrain.zip` archive contains UFlow model checkpoints from different stages of self-supervised optical flow training on pairs of retinal-wave frames.

For more information:

Taha, M., Özer, M., German, A., & Egger, B. (2026). *Learning Optical Flow from Retinal Waves*. UniReps: 4th Edition of the Workshop on Unifying Representations in Neural Models.

## Running experiments

**Run each script from its own directory.** Imports such as `from args import conf` and relative `data/` and `imgs/` paths depend on the working directory. The commands below start at the repository root and assume you have first edited the listed configuration files.

### 1. Configure a run

Edit the `args.py` in the stage you want to run. Review these settings before starting:

| Setting | What to configure |
| --- | --- |
| `path2traindb`, `path2valdb` | Absolute paths to your training and validation data |
| `usenet` | Backbone; use `resnet18` to follow the report |
| `dataset` | Dataset name used in output paths; this does not download data |
| `resume` | Empty string for a fresh run, or a compatible checkpoint to resume |
| `batch_size`, `epochs`, `lr`, `num_workers` | Training budget, learning rate, and loader workers |
| `lmdb` | Match the loader to the data format |
| `numof_classes`, `out_dim` | Match the cluster count or model dimensions for the stage |

Many Boolean arguments use `action='store_true'` with `default=True`. Passing `--flag False` will not disable them; change their defaults in the configuration file. Several entry points interpret their first positional argument as an argument-module name, so use the configuration-file workflow below instead of assuming `python main.py --flag ...` works everywhere. Inspect available settings without starting training using `python args.py --help` within the selected directory.

### 2. Pretrain an Autoencoder or SimCLR model

For an Autoencoder, configure `Autoencoder/Pretraining/args.py`, then run:

```bash
cd Autoencoder/Pretraining
python main.py
```

For SimCLR, configure `SimCLR/Pretraining/args.py`, then run from the repository root:

```bash
cd SimCLR/Pretraining
python main.py
```

**Clear SimCLR's default `resume` path for a new run:** it points to an existing checkpoint on the original HPC system. Set both database paths explicitly. When they are identical, these two pretraining scripts use a seeded 70% / 30% training / validation split.

Checkpoints are written beneath the stage's `data/weight/<usenet>/<dataset>/<timestamp>/` directory. They contain model weights and training histories, including losses and learning rates.

### 3. Generate pseudo-labels and train LDL

First train a SimCLR model. In `LDL/Pretraining/SimCLR_args.py`, set `resume` to its checkpoint, `path2db` to the source image database, and the model settings to match that checkpoint.

Review `datagen.py` before running it:

- `main(num_clusters=0, top_k=0)` selects the cluster count using silhouette scores over candidate counts; set `num_clusters` explicitly if needed.
- The output database path is hard-coded as `./data/imagenet1k/imagenet1k_train_labelled.lmdb`, even when the input is retinal waves. Change `dst` to the destination you want.
- The current implementation saves hard cluster labels; `top_k` is not used to construct soft targets.

Then run from the repository root:

```bash
cd LDL/Pretraining
python datagen.py
```

This writes the labeled LMDB, `data/pseudo_labels_ldl.h5`, and UMAP artifacts `data/udp_map.npy` and `data/udp_map.png` (filenames as implemented).

In the same directory, edit `args.py`: set `path2traindb` and `path2valdb` to the appropriate labeled databases, and set `numof_classes` to the generated cluster count. Then run:

```bash
python main.py
```

### 4. Train a downstream classifier

In `Finetuning/Training/args.py`, configure the ImageFolder data paths, class count, `model_type` (`Autoencoder`, `SimCLR`, or `LDL`), backbone, and `path2model`. Also review the corresponding `Autoencoder_args.py`, `SimCLR_args.py`, or `LDL_args.py` so the source model dimensions match.

**Current limitation:** `Finetuning/Training/main.py` checks that `path2model` exists but does not load its pretrained weights. It only loads weights from `resume`, after constructing the downstream model. Implement or verify pretrained-weight loading before using this script to reproduce transfer-learning results; a pretraining checkpoint is not equivalent to a downstream `resume` checkpoint.

After addressing that limitation, the entry point is:

```bash
cd Finetuning/Training
python main.py
```

Training records classification loss and Top-1 / Top-5 accuracy. Checkpoints are stored under the local `data/weight/` tree.

### 5. Evaluate and visualize

For a pretraining checkpoint, use the matching `Visualization/` directory. Match `args.py` to the checkpoint architecture, then edit `weight_name` and the checkpoint path in `main.py`. Create the parent `imgs/` directory before running; the scripts create only its checkpoint subdirectory.

For example, after configuring SimCLR visualization:

```bash
cd SimCLR/Visualization
mkdir imgs
python main.py
```

By default, Autoencoder visualization reads `data/weight/<weight_name>`, while SimCLR and LDL visualization read `data/weight/<model_type>/<weight_name>`; here the local `model_type` variable is a backbone name such as `resnet18`. Copy your checkpoint to the expected location or edit the load path.

For downstream checkpoints, configure `Finetuning/Evaluation/args.py`, the relevant model-specific argument file, and `weight_name` in `Finetuning/Evaluation/main.py`. Run `main.py` from that directory after creating `imgs/`. Outputs include loss, learning-rate, accuracy, and filter plots beneath the local `imgs/` directory.

## Reproducibility notes

This is research code with experiment-specific defaults. The report and current checkout describe different stages of development:

- The report's LDL method uses 250 clusters and soft distributions over the five nearest centroids. The current `LDL/Pretraining/datagen.py` produces hard labels, and `main.py` trains with cross-entropy.
- The report describes an ImageNet1k 10k subset; current downstream defaults reference a separate 100k-train / 10k-validation subset. Reconcile the data split and hyperparameters before comparing results.
- The fine-tuning checkpoint-loading limitation above prevents assuming that an unmodified run reproduces the report's pretrained initialization. The `freeze_pretrained` and `freeze_epoch` options are defined in `args.py` but are not applied in the current training script.
- Some loaders use `persistent_workers=True` unconditionally. Keep `num_workers` positive for those paths, or adjust loader construction before setting it to zero.
- Some scripts open interactive Matplotlib windows. For unattended runs, configure a noninteractive backend such as `Agg`.
- Backbone selectors list AlexNet, VGG, ResNet, ResNeXt, and DenseNet variants, but individual heads make architecture-specific assumptions. The report evaluates ResNet18.

## Attribution and citation

UReWaRD is by **Mohammed Taha**, supervised by **Bernhard Egger** at the Cognitive Computer Vision Lab, Friedrich-Alexander-Universität Erlangen-Nürnberg. Cite the [project report](report.pdf) when discussing these experiments. GitHub citation metadata is available in [`CITATION.cff`](CITATION.cff); a checked bibliography, including all 13 report references, is in [`references.bib`](references.bib).

See the [citation guide and report bibliography corrections](docs/CITATIONS.md) for SimCLR, LDL, autoencoder background, backbones, FractalDB code, and dataset references. Retain the [third-party software notices](THIRD_PARTY_NOTICES.md) when redistributing code.

For the original ReWaRD work, use the final [PMLR proceedings entry](https://proceedings.mlr.press/v243/cappell24a.html). The workshop and preprint date to 2023; the proceedings publication is 2024:

```bibtex
@inproceedings{cappell2024reward,
  title = {{ReWaRD}: Retinal Waves for Pre-Training Artificial Neural Networks Mimicking Real Prenatal Development},
  author = {Cappell, Benjamin and Stoll, Andreas and Umah, Chukwudi Williams and Egger, Bernhard},
  booktitle = {Proceedings of UniReps: the First Workshop on Unifying Representations in Neural Models},
  series = {Proceedings of Machine Learning Research},
  volume = {243},
  pages = {76--86},
  year = {2024},
  url = {https://proceedings.mlr.press/v243/cappell24a.html}
}
```

## License

Original UReWaRD contributions are licensed under the [MIT License](LICENSE). Inherited ReWaRD and FractalDB portions retain their MIT notices; torchvision-derived portions retain BSD 3-Clause terms. Full notices and their scope are recorded in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) and [`licenses/`](licenses/).

Dataset access and reuse follow the respective providers' terms. In particular, rwave-1024 and the committed derived sample images and clustering artifacts under `LDL/*/data/` are CC BY 4.0, credited to Benjamin Cappell for the source dataset and Mohammed Taha for processing. The software MIT license does not replace the data license or grant ImageNet distribution rights. See the third-party notices and adjacent data READMEs for details.
