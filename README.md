# Embedded Systems Design with Raspberry Pi — course slides

LaTeX (Beamer) slides of the course **Embedded Systems Design with Raspberry Pi**,
Universidad Politécnica de Madrid, ETSI de Sistemas de Telecomunicación.

The slides are taught together with two other repositories:

| Repository | Content |
|---|---|
| [rpi-buildroot-lab](https://github.com/mruizglz/rpi-buildroot-lab) | Course documentation: step-by-step labs (web and PDF) |
| [rpi-student-template](https://github.com/mruizglz/rpi-student-template) | Template of the repository that every student creates |
| **upm-rpi** (this one) | Slides used in class |

## Download the slides

Every push to `main` compiles all the presentations and publishes the PDFs in the
release [**1.0**](https://github.com/mruizglz/upm-rpi/releases/tag/1.0), which is
always replaced by the latest version.

| Presentation | Contents | Main file | Contents file |
|---|---|---|---|
| [Course presentation](https://github.com/mruizglz/upm-rpi/releases/download/1.0/UPMRPI-Presentation.pdf) | Credits and workload, schedule of the 12 sessions, assessment, resources, references and rules | `UPMRPI-Presentation.tex` | `trainingmaterials/presentation/presentation.tex` |
| [Introduction](https://github.com/mruizglz/upm-rpi/releases/download/1.0/UPMRPI-Introduction.pdf) | Raspberry Pi history and hardware, embedded systems and platform alternatives, market trends, embedded Linux on SoCs and ACAPs, AI at the edge | `UPMRPI-Introduction.tex` | `trainingmaterials/rpibasics/rpibasics.tex` |
| [Git I](https://github.com/mruizglz/upm-rpi/releases/download/1.0/UPMRPI-git-I.pdf) | Version control, the student repository from the template, SSH keys, daily commands, lab log and tags | `UPMRPI-git-I.tex` | `trainingmaterials/git-I/git1.tex` |
| [Git collaborative](https://github.com/mruizglz/upm-rpi/releases/download/1.0/UPMRPI-git-collaborative.pdf) | Branches, merging, pull requests, working in pairs with individual repositories, conflicts | `UPMRPI-git-collaborative.tex` | `trainingmaterials/git-II/git-collaborative.tex` |
| [I2C](https://github.com/mruizglz/upm-rpi/releases/download/1.0/UPMRPI-i2c.pdf) | The I2C bus, I2C in Linux with `I2C_RDWR`, MPU-6000 accelerometer and TCS34725 colour sensor registers, Project I | `UPMRPI-i2c.tex` | `trainingmaterials/i2c/i2c.tex` |
| [IoT application](https://github.com/mruizglz/upm-rpi/releases/download/1.0/UPMRPI-project2-iot.pdf) | Internet of Things, UDP client and server in C, requirements of the IoT project, ThingsBoard (optional), deliverables | `UPMRPI-project2-iot.tex` | `trainingmaterials/project2-iot/iot-project2.tex` |

## Repository structure

```
upm-rpi/
├── UPMRPI-*.tex              one main file per presentation (title page + \input of its contents)
├── common/common.tex         shared preamble: theme, packages, title, author, date
├── trainingmaterials/
│   ├── presentation/         contents and images of each presentation,
│   ├── rpibasics/            one folder per presentation
│   ├── git-I/
│   ├── git-II/
│   ├── i2c/
│   └── project2-iot/
├── UPM-logo.png              logo of the title page and the background
├── comment.sty
└── .github/workflows/latex.yml   CI: compiles the slides and publishes the release
```

Each main file `UPMRPI-<name>.tex` only loads `common/common.tex`, draws the title
page and includes the contents from `trainingmaterials/<folder>/`. The images of a
presentation are kept in the same folder as its contents.

## Build the slides locally

On Ubuntu 24.04:

```bash
sudo apt install latexmk texlive-latex-extra python3-pygments
latexmk -pdf -shell-escape UPMRPI-Presentation.tex
```

- `-shell-escape` is required: the code listings use the `minted` package, which
  calls Pygments.
- Replace `UPMRPI-Presentation.tex` with the presentation you want to build.
- Remove the auxiliary files with `latexmk -c` (or `latexmk -C` to remove the PDF too).
  The `.gitignore` already keeps them, and the PDFs, out of git.

## Editing the slides

- **Common settings** (theme, packages, title, date of the course) are in
  `common/common.tex`. A change there affects every presentation: build all of them
  before pushing.
- **Frames with code** (`minted`) must be declared as `\begin{frame}[fragile]`.
- **New presentation**:
  1. create `trainingmaterials/<folder>/<name>.tex` with the frames and put its images
     in the same folder;
  2. copy one of the `UPMRPI-*.tex` files as `UPMRPI-<name>.tex` and change its `\input`.

  The CI builds and publishes every `UPMRPI-*.tex` file of the root folder, so the
  workflow does not need any change.
- **Course data that changes every year** (dates, schedule, assistant, assessment
  dates) is in `trainingmaterials/presentation/presentation.tex` and in the
  `\date` of `common/common.tex`.

## Continuous integration

The workflow `.github/workflows/latex.yml` builds every `UPMRPI-*.tex` file with
`latexmk -pdf -shell-escape` on Ubuntu 24.04. The build stops at the first LaTeX error.

| Event | Build | Artifact `slides` | Release `1.0` |
|---|---|---|---|
| Push to `main` | yes | yes | replaced with the new PDFs |
| Manual run (*Actions* tab) | yes | yes | replaced with the new PDFs |
| Pull request to `main` | yes | yes | not changed |

A pull request only checks that the slides compile; the published PDFs change
only when the pull request is merged.

## Author

Mariano Ruiz — Departamento de Telemática y Electrónica, ETSI de Sistemas de
Telecomunicación, Universidad Politécnica de Madrid.
