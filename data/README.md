# Data

- **Source.** Antonio, N., de Almeida, A. and Nunes, L. (2019). "Hotel booking demand datasets." *Data in Brief* 22, 41-49. https://doi.org/10.1016/j.dib.2018.11.126. The article is open access under CC BY 4.0, which allows republishing with attribution. The file here is the combined copy published by TidyTuesday (11 February 2020).
- **File.** `hotels.csv`, on this repository's `data` release.
- **SHA-256.** `7c2ae42a7353905ea136e5c2287f17c92c5435826598bfbb8491c6f0c7b1fc06`. The notebook checks it before reading the file.
- **Unit of observation, sample size, time span.** One hotel booking per row; 119,390 rows (79,330 for the city hotel, which is all this project uses); arrival dates 1 July 2015 to 31 August 2017.

Download the release into this folder:

```bash
gh release download data --dir data --repo adeebkm/aii600-final-project
```

Or fetch the same file from the TidyTuesday repository:

```bash
curl -L -o data/hotels.csv https://raw.githubusercontent.com/rfordatascience/tidytuesday/master/data/2020/2020-02-11/hotels.csv
shasum -a 256 data/hotels.csv
```
