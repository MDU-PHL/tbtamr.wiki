Welcome to the tbtamr wiki!



At the moment `tbtAMR` is specific for illumina paired end reads. If you wish to use ONT data please use [TB-profiler](https://github.com/jodyphelan/TBProfiler). 

`tbtAMR` can be run with a single sample or in a batch approach. 

### Single sample

```
tbtamr run -r1 /path/to/R1.fq.gz -r2 /path/to/R2.fq.gz -px sample_name
```

### Batch 

```
tbtamr run -i /path/to/input.txt
```

This input file should have NO HEADER ahave 3 column (tab-separated) 

```
isolate_name    /path/to/read1.fq.gz    /path/to/read2.fq.gz
```

## Output files

In the standard run of `tbtAMR`, the following files will

## tbtAMR DB

`tbtAMR` comes with a modified mutational database, defined by validation at MDU for the purposes of reporting mutations in a public health and clinical setting in Victoria.

This database was created using `tb-profiler create_db` (from MDU fork of pathogen-profiler)

The following files are required in order to generate a custom database

* `genome.fasta` the reference for mutations in the database
* `genome.fasta.fai`
* `genome.gff`
* `barcode.bed` 
* a `csv` file
    * header ```Gene,Mutation,Drug,Confers,Interaction```

Creation can be done by navigating to a storage directory and running

```
conda activate tbtamr
tb-profiler create_db -p <db_prefix> -c <path_to_csv> --custom --db_name <name_of_db> --db_commit <some_unique_string> --db_author <name_of_author> --db_date <date_created>
```

