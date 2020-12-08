# In-depth Documentation and Examples

This page contains step by step examples of installing and running *Stand-alone RAPT* command line Docker image on a local machine.  Some basic knowledge of Unix/Linux commands, [NCBI-SKESA](https://github.com/ncbi/SKESA), and [NCBI-PGAP](https://github.com/ncbi/pgap) is useful in completing this tutorial.

# System Requirements

*Stand-alone RAPT* is run on the same machine where `run_rapt.py` is launched, therefore the machine must satisfy the following minimal requirements:<br>
- At least 4GB memory per CPU core<br>
- At least 8 CPU cores and 32 GB memory<br>
- Linux OS preferred, Windows 10 (pro or enterprise version) will also work but extra configuration is required<br>
- Internet connection (see below for firewall requirements)<br>
- Container runner installed (currently supports Docker/Podman/Singularity), Docker is recommended, below is a method to install Docker on a For a Ubuntu Linux machine, with version 18.04 LTS. Your operating system may require different commands. Please visit [Docker](https://docs.docker.com/engine/install/) for details.<br>

    ```bash
    ~$ sudo snap install docker
    ~$ sudo apt update
    ~$ sudo apt install -y docker.io
    ~$ sudo usermod -aG docker $USER
    ~$ exit
    ```
    <br>
    
    **re-log into your machine**
    ```
    ~$ docker run hello-world
    ```
    <br>
- Python 3 installed. Below is a method to install python on a linux machine<br>
    ```bash
    ~$ sudo apt install python
    ```
    <br>
- 100GB free storage space on disk<br>
<br>

**You are now ready to install and run RAPT** 
<br>
At your command prompt, download the latest release by executing the following commands:
<br>
```
~$ curl -sSLo rapt.tar.gz https://github.com/ncbi/rapt/releases/download/v0.2.0/rapt-v0.2.0.tar.gz
~$ tar -xzf rapt.tar.gz && rm -f rapt.tar.gz
```
<br>

Now you should have the `run_rapt.py` script in your current directory.
<br>

Running `run_rapt.py` with `-h` option will provide you instructions and options to run *Stand-alone RAPT*<br>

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

<br>

### Reference data
The default location of reference data is in the current working directory. RAPT will detect whether the proper version of reference data is available and automatically download if not. Downloaded reference data are stored in a version-named sub-directory, such as input-2020-07-09.build4716, so that multiple versions of reference data can exist side-by-side.  Users who run RAPT regularly may want to store the reference data in a dedicated location, in which case the --refdata-dir switch can be used to specify a location other than the current directory:
```bash
~$ run_rapt.py -q path/to/srr3496277.fastq --organism "Mycoplasma pirum" --strain "ATCC 25960" --refdata-dir path/to/refdata-dir
```
<br>

### Advanced options
* ```-D docker|podman|singularity```<br>
    If multiple runners are installed (highly discouraged), user can specify a particular one to use. If full path to the binary is provided, RAPT will use the path. Otherwise it must be specified in $PATH environment so that RAPT can find it.<br><br>
* ```-c MAXCPU, --cpus MAXCPU```<br>
    Specify the maximal number of CPUs the container should use.<br><br>
* ```-m MAXMEM, --memory MAXMEM```<br>
    Specify the maximal amount of memory (in GB) the container should use. Note: Singularity does not support dynamic resource limitation so the above options have no effect.<br><br>

### Firewall requirements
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
