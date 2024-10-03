<span style="color: #900; font-size: 15pt">As of December 2024, NCBI's pilot tool, Read assembly and Annotation Pipeline (RAPT) tool will no longer be available. We encourage you to check out NCBI’s suite of assembly and annotation tools including the genome assembler [SKESA](https://pubmed.ncbi.nlm.nih.gov/30286803/), the taxonomic assignment tool [ANI](https://pubmed.ncbi.nlm.nih.gov/29792589/), and the prokaryotic genome annotation pipeline ([PGAP](https://pubmed.ncbi.nlm.nih.gov/33270901/)). [Learn more...](https://ncbiinsights.ncbi.nlm.nih.gov/2024/09/16/rapt-to-retire-december-2024/)</span>

---

# Read Assembly and Annotation Pipeline Tool (RAPT) – Documentation
RAPT is a NCBI pipeline designed for assembling and annotating short genomic sequencing reads obtained from bacterial or archaeal isolates. RAPT consists of two major components, [SKESA](https://github.com/ncbi/SKESA) and [PGAP](https://github.com/ncbi/pgap). SKESA is a *de novo* assembler for microbial genomes based on DeBruijn graphs. PGAP is a prokaryotic genome annotation pipeline that combines *ab initio* gene prediction algorithms with homology-based methods. RAPT takes an SRA run or a fasta or fastq file of Illumina reads as input and produces an assembled and annotated genome. 

Watch [this short webinar](https://www.youtube.com/watch?v=7trM1pKAVXQ) to get started!

![RAPT](Images/RAPT_context_Apr2022.png)

RAPT is implemented as a *Docker image* for maximal portability. The image is hosted at dockerhub and is publicly accessible. Command line interface scripts are provided on github for download. Copy and paste the following command lines at your linux prompt to download and extract the files:
```
curl -sSLo rapt.tar.gz https://github.com/ncbi/rapt/releases/download/v0.5.5/rapt-v0.5.5.tar.gz
tar -xzf rapt.tar.gz && rm -f rapt.tar.gz
```

You should now have two scripts in your directory: `run_rapt_gcp.sh` and `run_rapt.py`. If you have a **Google Cloud Platform** account, you can run [GCP RAPT](GCP_RAPT_doc) with `run_rapt_gcp.sh`. Otherwise you may use the `run_rapt.py` to run [stand-alone RAPT](Standalone_RAPT_doc) on any computer as long as it meets a set of minimal requirements.

## Topics

* [GCP RAPT](GCP_RAPT_doc): For users with a Google Cloud Platform account.
* [Stand-alone RAPT](Standalone_RAPT_doc): For users with computers meeting a set of minimal requirements.
* [FAQs](FAQ)
* [Licensing terms](LICENSING%20TERMS)
* [References](References)

