# Enigma-PD-WML [![DOI](https://zenodo.org/badge/846437973.svg)](https://doi.org/10.5281/zenodo.23390749)

A containerised pipeline for segmention of white matter lesions (WML) from T1-weighted and FLAIR MRI images using FSL and UNet-pgs tools, outputting binary WML maps in subject-native and MNI space.

> [!IMPORTANT]
> The pipeline code is BSD 3-Clause licensed, but the pipeline depends on FSL and UNet-pgs, which
> are restricted to non-commercial use. See [LICENSE](LICENSE) for details.

## What does the pipeline do?

This pipeline allows white matter lesions (WML) to be segmented from a subject's T1-weighted and FLAIR MRI images from
the same scanning session. The analysis steps (including pre- and post- processing) make use of the following tools:

- [FSL (FMRIB Software Library)](https://fsl.fmrib.ox.ac.uk/fsl/docs/) : a library of analysis tools for FMRI, MRI and
  diffusion brain imaging data.

- [UNet-pgs](https://www.sciencedirect.com/science/article/pii/S1053811921004171?via%3Dihub) : a segmentation pipeline
  for white matter hyperintensities (WMHs) using U-Net.

Optional:

- [Nipoppy](https://nipoppy.readthedocs.io/en/stable/installation.html) : a Python package
  to structure DICOM and NIFTI images in BIDS format

For details of the processing steps, see the [pipeline documentation](/docs/pipeline.md).

The pipeline is available as a [Docker](https://www.docker.com/) or [Apptainer](https://apptainer.org/) container,
allowing it to be run on different systems.

## How to run the pipeline?

Setting up and running the pipeline requires the following steps, which are explained in detail in the sections below.

For a walk-through of how to use the pipeline, detailed information on the steps within the container, and the rationale
 behind each step, see our [ENIGMA-PD-WML pipeline toolbox paper](https://doi.org/10.1002/hbm.70714) in Human Brain
 Mapping.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TD
    installation("`Install prerequisites`")
    convert("`Ensure data is in a compatible format`")
    run("`Run the container with Docker / Apptainer`")
    installation --> convert
    convert --> run
```

## 1. Install prerequisites

If you want to run the container via Docker, install [Docker Desktop](https://docs.docker.com/get-started/get-docker/).
They have installation instructions for [Mac](https://docs.docker.com/desktop/install/mac-install/),
[Windows](https://docs.docker.com/desktop/install/windows-install/) and
[Linux](https://docs.docker.com/desktop/install/linux-install/) systems.

If you want to use Apptainer instead, then follow the
[installation instructions on their website](https://apptainer.org/docs/user/main/quick_start.html).

## 2. Convert data to BIDS format (if required)

<!-- markdownlint-disable MD028/no-blanks-blockquote -->
> [!NOTE]
> We recommend you convert your data to BIDS format before running the pipeline. If you prefer not to convert your data
> to BIDS, you can [run the pipeline on non-BIDS data](./docs/non-bids-data.md).

If your data isn't structured in BIDS format, we recommend you use [Nipoppy](https://nipoppy.readthedocs.io)
to restructure your data into the required format.

For detailed instructions on the BIDSification process, please see the
[excellent guide](https://github.com/ENIGMA-PD/FS7?tab=readme-ov-file#getting-started) written by the
ENIGMA-PD core team for the FreeSurfer 7 pipeline.

Once you have converted your data to BIDS format, your data directory should have the following
structure:

```bash
data
├───sub-1
│   └───ses-1
│       └───anat
│           ├───sub-1_ses-1_T1w.nii.gz
│           └───sub-1_ses-1_FLAIR.nii.gz
│
├───sub-2
│   └───ses-1
│       └───anat
│           ├───sub-2_ses-1_T1w.nii.gz
│           └───sub-2_ses-1_FLAIR.nii.gz
```

## 3. Run the container

>[!IMPORTANT]
> When running the container, make sure you run the command from the top-level directory
of your BIDS-structured data, e.g. the [`data` directory in this example folder structure](#2-convert-data-to-bids-format-if-required)
<!-- markdownlint-disable MD028/no-blanks-blockquote -->
> [!NOTE]
> There are some [optional arguments](#options) you can add to the end of the Docker / Apptainer command.
<!-- markdownlint-disable MD028/no-blanks-blockquote -->
> [!TIP]
> If you encounter issues when running the pipeline, check the [output logs](#output-logs) for any errors.

### Using Docker

The image is available on Docker Hub in the
[enigma-pd-wml](https://hub.docker.com/r/hamiedaharoon24/enigma-pd-wml/tags) repository.

To run the analysis using Docker:

```bash
docker run -v "${PWD}":/data hamiedaharoon24/enigma-pd-wml:<tag>
```

where `<tag>` is the version of the image you would like to pull.

For example, to run the analysis using version `1.2.0` of the image:

```bash
docker run -v "${PWD}":/data hamiedaharoon24/enigma-pd-wml:1.2.0
```

Please note, the image will be downloaded from Docker Hub the first time you run a particular version of the
image.

### Using Apptainer

To run the analysis with Apptainer, you will first need to build an image based on the Docker image
available on Docker Hub.

```bash
apptainer build enigma-pd-wml-<tag>.sif docker://hamiedaharoon24/enigma-pd-wml:<tag>
```

where `<tag>` is the version of the image you would like to pull. For example, to build an Apptainer
image from version `1.2.0` of the Docker image:

```bash
apptainer build enigma-pd-wml-1.2.0.sif docker://hamiedaharoon24/enigma-pd-wml:1.0.1
```

This will create an `enigma-pd-wml-1.2.0.sif` image file in your current working directory.

To run the analysis (changing the version number in the filename if necessary):

```bash
apptainer run --bind "${PWD}":/data enigma-pd-wml-1.2.0.sif
```

Note, this requires either:

- the `enigma-pd-wml-<tag>.sif` file is in your current working
  directory (which should be your top-level BIDS data directory)
- or, you provide the full path to the `.sif` file in the command

### Options

- `-n` : the number of jobs to run in parallel. Defaults to 1. See potential issues
  of [increased memory usage](#tensorflow-memory-usage) when running in parallel.

- `-o` : overwrite existing intermediate files

  When this flag is set, the pipeline will run all steps of the pipeline, overwriting any previous output for a given
  session.

  When this flag is not set, the pipeline will re-use any existing output files, skipping steps that have previously been
  completed. This is useful if, for example, the pipeline fails at a late stage and you want to run it again, without
  having to re-run time-consuming earlier steps. This is the default behaviour.

- `-f` : path to a file containing a list of subjects to target.

  The path must be relative to your data directory, and the file must be within the `data/` directory or one of its
  sub-directories. The file must contain one subject per line, e.g.

  ```bash filename="subjects.txt"
  sub-1
  sub-2
  sub-3
  ```

- `-s` : comma-separated list of subjects to include in the analysis, e.g. `-s sub-1,sub-2,sub-3`

- `-l` : path to CSV file containing list of subjects to include in the analysis. This should only be used if you would
  like to [run the pipeline on non-BIDS data](./docs/non-bids-data.md). This path must be relative to your data directory.

- `-q`: prefix to use for HTML files generated as part of the [QC workflow](./docs/qc_usage.md).

  E.g. a prefix of 'dataset_a' would result in html files named like: dataset_a_ENIGMA_WML_QC_Linear_01.html. If you are
  running the enigma-pd-wml pipeline multiple times with different datasets, you must set this prefix to a different
  value each time - otherwise, they may overwrite each other's QC progress.

> [!NOTE]
> If `-f`, `-s`, and `-l` are omitted, the pipeline will be run on all subjects and assume data is in BIDS format.
<!-- markdownlint-disable MD028/no-blanks-blockquote -->
> [!NOTE]
> If a CSV file is passed using the `-l` option, `-f` and `-s` will be ignored.

## Pipeline output

### Output images

After running your analysis, your data directory should have the following structure:

```bash
data
├── enigma-pd-wml.log
├── derivatives
│   └── enigma-pd-wml
│       │
│       ├── QC
│       │   ├── PNGS/
│       │   ├── QC_guide_examples/
│       │   ├── dataset_1_ENIGMA_WML_QC_Linear_01.html
│       │   └── dataset_1_ENIGMA_WML_QC_Nonlinear_01.html
│       │
│       ├── sub-1
│       │   ├── ses-1
│       │   │   ├── input/
│       │   │   ├── output/
│       │   │   ├── sub-1_ses-1.log
│       │   │   └── sub-1_ses-1_results.zip
│       │   └── ses-2
│       │       ├── input/
│       │       ├── output/
│       │       ├── sub-1_ses-2.log
│       │       └── sub-1_ses-2_results.zip
│       │
│       └── t1_volumes.csv
│
├── sub-1
│   ├── ses-1
│   │   └── anat
│   │       ├── sub-1_ses-1_FLAIR.nii.gz
│   │       └── sub-1_ses-1_T1w.nii.gz
│   └── ses-2
│       └── anat
│           ├── sub-1_ses-2_FLAIR.nii.gz
│           └── sub-1_ses-2_T1w.nii.gz
```

#### Session-level zip files

The pipeline will generate multiple `.zip` files - one per session, stored within the corresponding session
sub-folder, e.g. `derivatives/enigma-pd-wml/sub-1/ses-1/sub-1_ses-1_results.zip`.

These zip files should contain 16 files:

- `FLAIR_biascorr_brain_to_MNI_lin.nii.gz`: FLAIR bias-corrected brain linearly transformed to MNI space.

- `FLAIR_biascorr_brain_to_MNI_nonlin.nii.gz`: FLAIR bias-corrected brain non-linearly warped to MNI space.

- `results2mni_lin.nii.gz`: WML segmentations linearly transformed to MNI space.

- `results2mni_lin_combined`: Combined deep and periventricular WML segmentations linearly transformed to MNI space

- `results2mni_lin_deep.nii.gz`: WML segmentations (deep white matter) linearly transformed to MNI space.

- `results2mni_lin_jhuwmtracts.nii.gz`: WML segmentations (on jhu-icbm white matter tracts) linearly transformed to
  MNI space.

- `results2min_lin_perivent.nii.gz`: WML segmentations (periventricular) linearly transformed to MNI space.

- `results2mni_lin_striatal.nii.gz`: WML segmentations (on striatal connections) linearly transformed to MNI space.

- `results2mni_nonlin.nii.gz`: WML segmentations non-linearly warped to MNI space.

- `results2mni_nonlin_combined`: Combined deep and periventricular WML segmentations non-linearly warped to MNI space

- `results2min_nonlin_deep.nii.gz`: WML segmentations (deep white matter) non-linearly warped to MNI space.

- `results2mni_nonlin_jhuwmtracts.nii.gz`: WML segmentations (on jhu-icbm white matter tracts) non-linearly warped
  to MNI space.

- `results2mni_nonlin_perivent.nii.gz`: WML segmentations (periventricular) non-linearly warped to MNI space.

- `results2mni_nonlin_striatal.nii.gz`: WML segmentations (on striatal connections) non-linearly warped to MNI space.

- `T1_biascorr_brain_to_MNI_lin.nii.gz`: T1 bias-corrected brain linearly transformed to MNI space.

- `T1_biascorr_brain_to_MNI_nonlin.nii.gz`: T1 bias-corrected brain non-linearly warped to MNI space.

> [!NOTE]
> If running the pipeline as part of the ENIGMA-PD-WML project, please send these zip files to the ENIGMA-PD-WML team.

#### Intermediate files

The pipeline generates several intermediate files. These are stored in the `derivatives/enigma-pd-wml/<subject>/<session>/input`
and `derivatives/enigma-pd-wml/<subject>/<session>/output` folders.

### Output logs

Pipeline logs can be found at:

- `enigma-pd-wml.log`: contains minimal information about the initial pipeline setup, as well as the QC html
  generation step.

- `derivatives/enigma-pd-wml/<subject>/<session>/<subject>_<session>.log`: one log per session; contains information about
  the various processing steps.

## Analysis of longitudinal data

The pipeline can be applied to longitudinal datasets by storing the T1-weighted and FLAIR images from the first imaging
visit in `data/<subject>/ses-1/anat`, with images from subsequent visits stored in sequential session folders
(e.g., `ses-2`, `ses-3`) and running the pipeline as described above.

The pipeline automatically outputs a csv file
`data/derivatives/enigma-pd-wml/t1_volumes.csv` which contains the estimated brain volume (in mm³) in native T1-weighted space and MNI space, as well as the factor used to scale the brain from T1-weighted to MNI space for each subject and session.

These values are generated from `fsl_anat` and can be used for head-size normalisation in longitudinal analyses (for more information see the
 [FSL documentation](https://fsl.fmrib.ox.ac.uk/fsl/docs/structural/fsl_anat.html)).

> [!NOTE]
> The `t1_volumes.csv` file is automatically generated by the pipeline regardless of whether is it being applied to cross-sectional or longitudinal data.

## Quality control

As the pipeline is fully automated, an interactive QC procedure has been developed to check the pipeline has performed
correctly and the outputs are of adequate quality for further analyses.

The pipeline produces QC files under `derivatives/enigma-pd-wml/QC` that can be opened in a browser
interface to allow interactive assessment of the output images.

> [!NOTE]
> Please assess quality using the segmentations non-linearly warped to MNI space first. The segmentations linearly
> registered to MNI space are also provided for further checking if any issues are spotted.

See the [quality control docs](docs/qc_usage.md) for more information on how to use this feature.
[Technical details](docs/qc_pipeline.md) are also provided.

## Periventricular and deep WML clustering

The ENIGMA-PD-WML pipeline uses a 10 mm fixed distance from the ventricles to categorise WML as periventricular and deep;
however, this approach can split large confluent lesions, resulting in the same lesion being classified as both
periventricular and deep.

The [Enigma-PD-WML-Clustering pipeline](https://github.com/reneemapa1/Enigma-PD-WML-Clustering) has been developed to
use output images from the ENIGMA-PD-WML pipeline to classify WML in subjects with a high lesion load (> 10 cm³) as
periventricular, deep and confluent.

This can be run as an optional module following completion of the ENIGMA-PD-WML pipeline and results in three binary
lesion maps:

- `periventricular_lesions.nii.gz`: WML entirely within 10 mm of the ventricles.
- `deep_lesions.nii.gz`: WML entirely outside the 10 mm boundary.
- `confluent_lesions.nii.gz`: WML spanning the 10 mm boundary (only in high lesion load subjects).

For more details see [Enigma-PD-WML-Clustering](https://github.com/reneemapa1/Enigma-PD-WML-Clustering).

## Visualisation of WML distribution

To help identify the locations of WML and their distributions, various outputs from the pipeline listed above allow lesions to be identified in periventricular and deep white matter and white matter tracts.

In addition to this, the [Bullseye tool](https://doi.org/10.1016/j.neurad.2017.10.001) can be used to visualise WML distribution by parcellating the brain into four equidistant layers (from the ventricles to the cortex) and nine lobar zones, producing thirty-six distinct regions in which WML burden can be assessed. The results can be displayed in Bullseye plots, examples of which are shown in the figure below.

![Example Bullseye plots](./docs/images/bullseye_examples.png)

Code for application of Bullseye to the pipeline outputs is available in [Bullseye scripts](https://github.com/csudre/BaMoS/tree/master/bullseye_scripts), developed by Carole Sudre.

## Troubleshooting/FAQs

- What are the imaging requirements?
  - The pipeline requires a T1-weighted and FLAIR image in NIfTI format for each subject and session, acquired on a scanner with a minimum field strength of 1.5T and a slice thickness of 5 mm or less.

- What are the computing requirements?
  - The pipeline can be run on all systems including Mac, Windows and Linux. It requires a CPU and a minimum of 32 GB of RAM for efficient performance. A GPU is not required. The files required and generated take up approximately 800 MB of storage per subject per session.

- How long does the pipeline take to run?
  - The pipeline takes approximately 30 minutes to run per subject per session. Running the pipeline in parallel can speed up overall processing time for a dataset but requires a greater memory usage.

- What happens if the pipeline fails?
  - If the pipeline fails on a single subject / session it will continue to run on all other subjects and sessions within the data directory. To help troubleshoot, individual log files are provided at `data/derivatives/enigma-pd-wml/<subject>/<session>/<subject>_<session>.log` and an overall log file at `data/enigma-pd-wml.log`. By default, re-running the pipeline skips any successfully completed steps.

- Why are outputs available both linearly registered and non-linearly warped to MNI space?
  - Linearly registered outputs are provided for volumetric accuracy and non-linearly warped outputs are provided for neuroanatomical accuracy.

### Tensorflow memory usage

A common issue is UNet-pgs failing due to high memory usage. You may see warnings / errors in your subject logs
similar to:

- `tensorflow/core/framework/allocator.cc:124] Allocation of 675840000 exceeds 10% of system memory.`

- `/WMHs_segmentation_PGS.sh: line 14: 69443 Killed`

You may want to try:

- Running the pipeline on a system with more memory.

- Reducing the number of jobs passed to the `-n` option (if you're using it). This will slow down the pipeline, but
  also reduce overall memory usage.

## For developers

Some brief notes on the development setup for this repository are provided in a
[separate developer docs file](/docs/developer.md).

## Licence

The source code in this repository is licensed under the BSD 3-Clause Licence. However, this pipeline
requires FSL and UNet-pgs to run, both of which are restricted to non-commercial / academic research
use. Commercial use of this pipeline requires a separate FSL licence from Oxford University Innovation
(`fsl@innovation.ox.ac.uk`) and separate permission from the UNet-pgs authors.

See the [LICENSE](LICENSE) file for the full BSD 3-Clause text and third-party licensing details, and
the [FSL licence page](https://fsl.fmrib.ox.ac.uk/fsl/docs/license.html) for FSL's terms.

## Contributors

### Creators

Dr Sarah Al-Bachari, Miss Shauna Angell, Dr Hamied Haroon, Dr Robin Long, Miss Renee Mapa, Dr Kimberly Meechan, Dr Paul Smith and Miss Sunanda Somu. With specialist input from Professor Neda Jahanshad, Dr Conor Owens-Walton and Dr Chris Vriend.

### Acknowledgements and Thanks

Academy of Medical Sciences and Professor Schrag for directly supporting the project.  The Centre for Advanced Research
Computing at UCL. All members of the ENIGMA-PD core team. Professor Laura Parkes and the University of Manchester
computing facilities.

## Publications

- [Comparison of Automated White Matter Lesion Segmentation Approaches for use in Large, Multi-Site Data Analyses in Parkinson’s Disease](https://doi.org/10.3389/fnins.2026.1904361), *Frontiers in Neuroscience*, doi: 10.3389/fnins.2026.1904361
- [The ENIGMA-PD-WML Pipeline: A Containerized, User-Friendly Approach for Accurate, Standardized Segmentation of White Matter Lesions in Multi-Site MRI Data](https://doi.org/10.1002/hbm.70714), *Human Brain Mapping*, doi: 10.1002/hbm.70714

## Citations

`FSL`:

- M. Jenkinson, C.F. Beckmann, T.E. Behrens, M.W. Woolrich, S.M. Smith. FSL.
  NeuroImage, 62:782-90, 2012

- Jenkinson, M., Bannister, P., Brady, J. M. and Smith, S. M. Improved Optimisation for the
  Robust and Accurate Linear Registration and Motion Correction of Brain Images.
  NeuroImage, 17(2), 825-841, 2002.

- Andersson JLR, Jenkinson M, Smith S (2010) Non-linear registration, aka spatial normalisation.
  FMRIB technical report TR07JA2

- Zhang, Y. and Brady, M. and Smith, S. Segmentation of brain MR images through a
  hidden Markov random field model and the expectation-maximization algorithm.
  IEEE Trans Med Imag, 20(1):45-57, 2001

- L. Griffanti, G. Zamboni, A. Khan, L. Li, G. Bonifacio, V. Sundaresan,
  U. G. Schulz, W. Kuker, M. Battaglini, P. M. Rothwell, M. Jenkinson (2016)
  BIANCA (Brain Intensity AbNormality Classification Algorithm): a new tool for
  automated segmentation of white matter hyperintensities. Neuroimage. 141:191-205

`UNet-pgs`:

- Park, G., Hong, J., Duffy, B. A., Lee, J. M., & Kim, H. (2021). White matter hyperintensities segmentation
  using the ensemble U-Net with multi-scale highlighting foregrounds.Neuroimage, 237, 118140.

`Nipoppy`:

- <https://github.com/nipoppy/nipoppy.git>, doi: 10.5281/zenodo.8084759
