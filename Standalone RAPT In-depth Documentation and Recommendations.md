This page contains the prerequisites and instructions for running *Stand-alone RAPT* on a local machine using the `run_rapt.py` python interface. "Local" means the same machine as where `run_rapt.py` is downloaded executed. It could be a physical machine on premise, or more conveniently, a cloud VM instance.
Some basic knowledge of Unix/Linux commands, [SKESA](https://github.com/ncbi/SKESA), and [PGAP](https://github.com/ncbi/pgap) is useful.
Please see our [wiki page](https://github.com/ncbi/rapt/wiki) for References, Licenses and FAQs.

   * [System Requirements](#system-requirements)<br>
   * [Get the RAPT command-line interface](#interface)<br>
   * Try RAPT
       * [Starting from an SRA run](#example-sra-run)<br>
       * [Starting from fastq or fasta file](#example-fastx)<br>
   * [Review the output](#rapt-output)<br>
   * [Additional information]("additional-info")<br>

<a name="system-requirements"></a>
# System Requirements
  
*Stand-alone RAPT* is run on the same machine where `run_rapt.py` is launched, therefore the machine must satisfy the following minimal requirements:<br>
- At least 4 GB memory per CPU core<br>
- At least 8 CPU cores and 32 GB memory<br>
- Linux OS preferred, Windows 10 (pro or enterprise version) will also work but extra configuration is required.<br>
- 100 GB free storage space on disk<br>
- Internet connection (see Additional information section below for firewall requirements)<br>
- Container runner installed (currently one of Docker/Podman/Singularity). Docker is recommended, below is a method to install Docker on a Ubuntu Linux machine, with version 18.04 LTS. Your operating system may require different commands. Please visit [Docker](https://docs.docker.com/engine/install/) for details.<br>

    ```bash
    ~$ sudo snap install docker
    ~$ sudo apt update
    ~$ sudo apt install -y docker.io
    ~$ sudo usermod -aG docker $USER
    ~$ exit 
    ```   
  re-log into your machine<br>
    ```
    ~$ docker run hello-world
    ```   
 - Python 3 installed. Below is a method to install python on a linux machine   
    ```bash
    ~$ sudo apt install python
    ```   
You are now ready to run RAPT.<br>

<a name="interface"></a>
# Get the RAPT command-line interface
1. Log into the machine where you wish to run RAPT   
2. At your command prompt, download the latest release by executing the following commands:<br>  
```
~$ curl -sSLo rapt.tar.gz https://github.com/ncbi/rapt/releases/download/v2.2.3/rapt-v2.2.3.tar.gz
~$ tar -xzf rapt.tar.gz && rm -f rapt.tar.gz
```
Now you should have the `run_rapt.py` script in your current directory.<br>

3. Run `./run_rapt.py -h` to see the *Stand-alone RAPT* usage information<br>

```bash
~$ ./run_rapt.py -h
usage: run_rapt.py [-h] [-a ACXN | -q FASTQ | -v | --test] [--organism ORGA]
                   [--strain STRAIN] [--skesa-only] [--no-usage-reporting]
                   [-o OUTDIR] [--refdata-dir REFDATA_HUB] [-c MAXCPU]
                   [-m MAXMEM] [--tag JOBID] [-D {docker,podman,singularity}]

Read Assembly and Annotation Pipeline Tool (RAPT)

optional arguments:
  -h, --help            show this help message and exit
  -a ACXN, --submitacc ACXN
                        Run RAPT on an SRA run accession (sra_acxn).
  -q FASTQ, --submitfastq FASTQ
                        Run RAPT on Illumina reads in FASTQ or FASTA format.
                        The file must be readable from the computer that runs
                        RAPT. The --organism argument is mandatory for this
                        type of input, while the --strain argument is
                        optional.
  -v, --version         Display the current RAPT version
  --test                Run a test suite. When RAPT does not produce the
                        expected results, it may be helpful to use this
                        command to ensure RAPT is functioning normally.
  --organism ORGA       Specify the binomial name or, if the species is
                        unknown, the genus for the sequenced organism. This
                        identifier must be valid in NCBI Taxonomy.
  --strain STRAIN       Specify the strain of the organism
  --skesa-only          Only assemble sequences to contigs, but do not
                        annotate.
  --no-usage-reporting  Prevents usage report back to NCBI. By default, RAPT
                        sends usage information back to NCBI for statistical
                        analysis. The information collected are a unique
                        identifier for the RAPT process, the machine IP
                        address, the start and end time of RAPT, and its three
                        modules: SKESA, taxcheck and PGAP. No personal or
                        project-specific information (such as the input data)
                        are collected
  -o OUTDIR, --output-dir OUTDIR
                        Directory to store results and logs. If omitted, use
                        current directory
  --refdata-dir REFDATA_HUB
                        Specify a location to store reference data used by
                        RAPT. If omitted, use output directory
  -c MAXCPU, --cpus MAXCPU
                        Specify the maximal CPU cores the container should
                        use.
  -m MAXMEM, --memory MAXMEM
                        Specify the maximal memory (number in GB) the
                        container should use.
  --tag JOBID           Specify a custom string to tag the job
  -D {docker,podman,singularity}, --docker {docker,podman,singularity}
                        Use specified docker compatible program to run RAPT
                        image
~$
```   

# Try an example 
To run RAPT, you need the Illumina-sequenced reads for the genome you wish to assemble and annotate. These can be located in a fasta or fastq file on the machine where you wish to run RAPT, or they can be in a run in the NCBI Sequence Read Archive (SRA).<br>
Important: 1. Only reads sequenced on **Illumina machines** can be used by RAPT. 2. The reads provided should be from a single isolate.

<a name="example-sra-run"></a>
## Starting from an SRA run
To demonstrate how to run RAPT, we are going to use SRR3496277, a set of reads available in SRA for *Mycoplasma pirum*.<br>
This example takes about one hour to complete on a 16-CPU 64 GB machine (time may vary depends on the configuration of the computer).<br>
Run the following command, the outputs and logs will be located in the current directory when the job finishes.<br>
```
~$ ./run_rapt.py -a srr3496277
RAPT is now running, it may take a long time to finish. To see the progress, track the verbose log file /path/to/current_dir/raptout_a1b1234567/verbose.log.
~$ 
```
All output files and logs will be located in a subdirectory named `raptout_xxxxxxxxxx` under current directory. `xxxxxxxxxx` is the RUNID generated by `run_rapt.py`, unique to each time it is launched. Please note that some runs may take up to 24 hours.<br>

<a name="example-fastx"></a>
## Starting from a fastq or fasta file
You can use a fastq or a fasta file produced by an Illumina sequencer as input to RAPT. This file can contain paired-end reads, with the two reads of a pair adjacent to each other (interleaved) in the file, or single-end reads. Note that the quality scores are not necessary. The file needs to be on the local file system.
The organism name assigned to the reads needs to be provided on the command line. It can be the genus species, or the the genus only if the species is not defined. The organism name must be known to the [NCBI Taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy). The strain can optionally be provided with the `--strain` parameter.<br>
Here is an example command:<br>

```bash
~$ ./run_rapt.py -q path/to/myreads.fastq --organism "Mycoplasma pirum" --strain "ATCC 25960"
RAPT is now running, it may take a long time to finish. To see the progress, track the verbose log file /home/username/raptout_a2b2345678/verbose.log.
~$ 
```
<a name="rapt-output"></a>
# Review the output
The default location for the output is the current directory. Each run will create a tarballed subdirectory bearing the name raptout_RUNID, where RUNID is a random 10-character string. (The `--tag JOBID` switch can be used to specify a human-readable job id which will be appended after the random RUNID for easy recognition). The tarball contains the following files:<br>

* Assembly results:<br>
    * skesa_out.fa: multifasta files of the assembled contigs produced by SKESA<br>
    * assembly_stat_report.tsv: assembly statistics (contig count, base count, min contig length, max contig length, contig N50, contig L50)<br>   
* Taxonomy verification:<br>
    * ani-tax-report.txt: results of the taxonomy check on the assembled sequences reported by [the Average Nucleotide Identity tool](https://www.ncbi.nlm.nih.gov/pubmed/29792589), in text format. The possible statuses are:<br>
    CONFIRMED: The organism name associated with the input reads, and assigned to the genome, has been confirmed by ANI. The submitted genus matches the genus of the ANI-predicted organism.<br>
    MISASSIGNED: The organism has been found to be misassigned to the genome. The submitted genus does not match the genus of the ANI-predicted organism.<br>
    INCONCLUSIVE: The organism cannot be identified (due to lack of a close enough type assembly in GenBank)<br>
    CONTAMINATED: The genome is contaminated with sequences from an organism other than the submitted organism.<br>
    * ani-tax-report.xml: same as above, in XML format<br>
 See a [detailed description of the taxonomy verification output](https://github.com/ncbi/pgap/wiki/Taxonomy-Check) for more information.<br>
* PGAP annotation results in multiple formats:<br>
    * annot.gbk: annotated genome in GenBank flat file format<br>
    * annot.gff: annotated genome in GFF3 format<br>
    * annot.sqn: annotated genome in ASN format<br>   
    * annot.faa: multifasta file of the proteins annotated on the genome<br>    
    * calls.tab: tab-delimited file of the coordinates of detected foreign sequence. Empty if no foreign contaminant was found.<br>   
 See a [detailed description of the annotation output files](https://github.com/ncbi/pgap/wiki/Output-Files) for more information.<br>
* Execution logs:<br>
    * concise.log: log file containing the major events in a run<br>
    * verbose.log: all messages, with time stamps<br>


<a name="additional-info"></a>
# Additional information
## Reference data
The default location for reference data is the current working directory. RAPT will detect whether the proper version of reference data is available and automatically download it if it is not found. Downloaded reference data are stored in a version-named sub-directory, such as input-2020-07-09.build4716, so that multiple versions of reference data can exist side-by-side. Users who run RAPT regularly may want to store the reference data in a dedicated location, in which case the `--refdata-dir` switch can be used to specify a location other than the current directory:<br>
```bash
~$ run_rapt.py -q path/to/myreads.fastq --organism "Mycoplasma pirum" --strain "ATCC 25960" --refdata-dir path/to/refdata-dir
```   

## Advanced options
* ```-D docker|podman|singularity```<br>
If multiple runners are installed (highly discouraged), you can specify a particular the runner to use. If a full path to the binary is provided, RAPT will use the path. Otherwise it must be specified in $PATH environment so that RAPT can find it.<br>
* ```-c MAXCPU, --cpus MAXCPU```<br>
    Specify the maximal number of CPUs the container should use.<br>
* ```-m MAXMEM, --memory MAXMEM```<br>
    Specify the maximal amount of memory (in GB) the container should use. Note: Singularity does not support dynamic resource limitation so the above options have no effect.
    
## Firewall requirements
It will be necessary to allow egress to the NCBI network services used by rapt for SRA access.<br>

A complete list of SRA network resources is available at [Firewall and Routing Information](https://github.com/ncbi/sra-tools/wiki/Firewall-and-Routing-Information). RAPT may use the servers listed below; under normal circumstances, only `www.ncbi.nlm.nih.gov` and `locate.ncbi.nlm.nih.gov` will see traffic. If firewall modification is cumbersome (for example, due to a need to communicate with a systems group who may not respond immediately), it is safest to request access to ```sra-download.ncbi.nlm.nih.gov``` as well.<br>
<br>
For convenience, the relevant information is reproduced below. The SRA information above is authoritative in case of any disagreement.<br>
<br>
The general rule for SRA Toolkit tools is that they will use the https (443) port for TCP communications.<br>
<br>

### Servers used by RAPT
```
www.ncbi.nlm.nih.gov
    130.14.29.110

locate.ncbi.nlm.nih.gov
    130.14.29.113

sra-download.ncbi.nlm.nih.gov
    130.14.250.24
    130.14.250.25
    130.14.250.26
    130.14.250.27
    165.112.9.231
    165.112.9.232
```
<br>

### Subnets
```
130.14.0.0/16, netmask 255.255.0.0
165.112.9.0/24, netmask 255.255.255.0
```
<br>

If you have other questions, please visit our [FAQs page](FAQ).
