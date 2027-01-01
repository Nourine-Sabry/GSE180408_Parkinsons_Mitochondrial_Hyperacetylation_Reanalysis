# GSE180408_Parkinsons_Mitochondrial_Hyperacetylation_Reanalysis
Reanalysis of the dataset GSE180408 from the paper "Mitochondrial Stress-induced H4K12 Hyperacetylation Dysregulates Transcription in Parkinson's Disease" (Huang et al., 2024))

## About the dataset:

## Aim of this reanalysis:

## Methodology:

```
conda create -n NGS -c conda-forge -c bioconda fastqc multiqc fastp hisat2 samtools subread
conda activate NGS
```

```
mkdir -p gse180408 && cd gse180408
S="Control1 Control2 Control3 MitoPark1 MitoPark2 MitoPark3"
```

```
mkdir -p fastq
for pair in SRR15194154:Control1 SRR15194155:Control2 SRR15194156:Control3 \
            SRR15194157:MitoPark1 SRR15194158:MitoPark2 SRR15194159:MitoPark3; do
  srr=${pair%%:*}; name=${pair##*:}
  for u in $(curl -s "https://www.ebi.ac.uk/ena/portal/api/filereport?accession=$srr&result=read_run&fields=fastq_ftp&format=tsv" | tail -n 1 | tr ';' ' '); do
    wget -c -O fastq/${name}_${u##*_} "ftp://$u"
  done
done
ls -lh fastq/
```

```
for s in $S; do echo $s $(( $(zcat fastq/${s}_1.fastq.gz | wc -l) / 4 )); done
```

```
mkdir -p qc_raw trimmed qc_trimmed
fastqc --threads 8 --outdir qc_raw fastq/*.fastq.gz
multiqc qc_raw --outdir qc_raw
```



## Results:

## Discussion:

## Conclusion:

## References:

## Tools used:

