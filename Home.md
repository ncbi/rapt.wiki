# Read Assembly and Annotation Pipeline Tool (RAPT) – Documentation
RAPT is a NCBI pipeline designed for assembling and annotating short genomic sequencing reads obtained from bacterial or archaeal isolates. RAPT consists of two major components, [SKESA](https://github.com/ncbi/SKESA) and [PGAP](https://github.com/ncbi/pgap). SKESA is a *de novo* assembler for microbial genomes based on DeBruijn graphs. PGAP is a prokaryotic genome annotation pipeline that combines *ab initio* gene prediction algorithms with homology-based methods. RAPT takes an SRA run or a fasta or fastq file of Illumina reads as input and produces an assembled and annotated genome. 

Watch [this short webinar](https://www.youtube.com/watch?v=7trM1pKAVXQ) to get started!

![RAPT](Images/RAPT_context4.png)

RAPT is implemented as a *Docker image* for maximal portability. The image is hosted at dockerhub and is publicly accessible. Command line interface scripts are provided on github for download. Copy and paste the following command lines at your linux prompt to download and extract the files:
```
curl -sSLo rapt.tar.gz https://github.com/ncbi/rapt/releases/download/v0.4.0/rapt-v0.4.0.tar.gz
tar -xzf rapt.tar.gz && rm -f rapt.tar.gz
```

You should now have two scripts in your directory: `run_rapt_gcp.sh` and `run_rapt.py`. If you have a **Google Cloud Platform** account, you can run [GCP RAPT](GCP%20RAPT%20In-depth%20Documentation%20and%20Examples) with `run_rapt_gcp.sh`. Otherwise you may use the `run_rapt.py` to run [stand-alone RAPT](Standalone%20RAPT%20In-depth%20Documentation%20and%20Recommendations) on any computer as long as it meets a set of minimal requirements.

## Topics

* [GCP RAPT](GCP%20RAPT%20In-depth%20Documentation%20and%20Examples): For users with a Google Cloud Platform account.
* [Stand-alone RAPT](Standalone%20RAPT%20In-depth%20Documentation%20and%20Recommendations): For users with computers meeting a set of minimal requirements.
* [FAQs](FAQ)
* [Licensing terms](LICENSING%20TERMS)
* [References](References)

