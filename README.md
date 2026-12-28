<div align="center">

# Stats Studio

**From a table of observations to a regression model, without writing code.**

![Beta 6](https://img.shields.io/badge/version-3.0.0_beta_6-6246bf?style=flat-square) ![Windows x64](https://img.shields.io/badge/Windows-x64-1265b4?style=flat-square) ![Rust and egui](https://img.shields.io/badge/Rust-egui-b94e25?style=flat-square)

[**Download Windows installer ↓**](https://github.com/demonking689/Stats-Studio-v0.1.0-/releases/download/v3.0.0-beta.6/StatsStudioSetup.exe) · [Release notes & checksum](https://github.com/demonking689/Stats-Studio-v0.1.0-/releases/tag/v3.0.0-beta.6) · [Report a bug](https://github.com/demonking689/Stats-Studio-v0.1.0-/issues/new)

</div>

## Try a five-minute analysis

Do students who study longer tend to score higher? Enter these fictional observations in the data editor.

| Study hours | Exam score |
| ---: | ---: |
| 1 | 54 |
| 2 | 63 |
| 3 | 60 |
| 4 | 78 |
| 5 | 80 |

1. Plot study hours on the horizontal axis and score on the vertical axis.
2. Run a simple linear regression with score as the outcome and hours as the predictor. Include an intercept.
3. Check your result against **score = 46.5 + 6.7 × hours**. The trend is positive even though the third score dips. This small example illustrates association, not causation.

## What you can do

| Task | Tools |
| --- | --- |
| Prepare a dataset | Edit observations and variables in a desktop grid |
| Compare groups | Summarize values in pivot tables and run statistical tests |
| Explore relationships | Create charts and fit regression models |

## Install on Windows x64

Download **StatsStudioSetup.exe** above. Compare its SHA-256 hash with the release page before running the setup wizard. In PowerShell, from your download folder, run

~~~powershell
Get-FileHash .\StatsStudioSetup.exe -Algorithm SHA256
~~~

> **Beta notice** · The installer is unsigned. Statistical validation is ongoing. Verify important results independently. This repository distributes Windows installers. GitHub's automatic source archives do not install the app.

## Help improve Stats Studio

If a result looks wrong, [open an issue](https://github.com/demonking689/Stats-Studio-v0.1.0-/issues/new) with a tiny fictional dataset, test settings, expected value and actual output. Please leave out personal data.

If Stats Studio helped with your research or coursework, star this repository so you can find it again.

[More projects by demonking689](https://github.com/demonking689?tab=repositories)
