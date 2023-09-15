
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
|Seq_ID | The name of the sequence |
|Species | The species determined by `tbtamr`|
| Phylogenenetic lineage | One of the 9 lineages defined by [Napier et al](https://genomemedicine.biomedcentral.com/articles/10.1186/s13073-020-00817-3)|
| Drug_name | Variants (Phenotype\|Confidence) OR No mechanism identified | 
|Median genome coverage| median coverage |
|Percentage reads mapped| percentage of sample reads that aligned to H37rV|
|Quality | Pass or Fail - depending on the the Median genome coverage and Percentage of reads mapped|
|Database version | the version of the `tbtamr` database used to generate the results|

#### Species

`tbtamr` is validated to identify 
* _M. tuberculosis_ senso stricto
* _M. bovis_ and _M. bovis_ BCG
* _M. caprae_
* _M. orygis_

#### Not reportable

If you do not use the `--exclude_not_reportable` some mutations will be reported with `Not reportable` in the confidence space. This indicates that  the mutation reported has been proposed as a resistance conferring mutation - but has not been supported by validation or published experimental work. These may be used in a more research focussed way or to monitor the occurence of these variants in a prospective way.
