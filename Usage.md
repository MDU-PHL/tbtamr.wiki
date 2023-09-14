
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


### Other options

`tbtAMR` tries to be polite and not clog up your system with files you probably don't need to keep under normal circumstances. However, there may be times you would like to keep these files. You can add the `--keep` to keep all files or `--keep_bam`.

