
## Output files

In the standard run of `tbtAMR`, the following files will be created for each sample

| Filename | Description | 
|:---:|:---:|
|`tbtamr_report.csv`| This file can be opened in excel and used directly as a per-patient report |
|`tbtamr.json`| This is a .json version of the `tbtamr.csv` file |
|`tbtamr.csv` | This is a .csv file with the tbtamr results for each sample |

When running in batch mode you will also see a `tbtamr.csv` file in the run directory, which is a line list of all results from `tbtamr` for all sequences input into the tool.
 
If you use the `--keep` flag all `TB-Profiler` intermediate tools will also be kept and prefixed with `tb-profiler`

### `tbtamr.csv`

| Column name | Descrition | 
|:---:|:---:|
