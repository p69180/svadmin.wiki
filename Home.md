# storage_watchdog.py

## file location
`svadmin/storage_monitor/storage_watchdog.py`

## Overview
* Screen files with various filters and summarize result grouped by user.
* Used for monitoring newly generated files, its sizes and creators.
* Only the root user may run this script.
* Filtering criteria include modification time and file size.
* It is a pure python script written for python version 3. Run like:
    ```
    python3 storage_watchdog.py ...
    ```
* There are 2 subcommands, "run" and "interim".

## subcommand `run`
* Quick usage: just run below code at a directory where you want the result to be saved:
  ```
  python3 storage_watchdog.py run
  ```
* Run below code to see detailed help message:
  ```
  python3 storage_watchdog.py run -h
  ```
* How it works
  * It initiates a new file screening session, which is performed with linux `find` utility. 
  * Initially, all subdirectories below `--search-topdir`, at most `--depth` lower than `--search-topdir` are identified. These are called `search-subdir`s.
  * For each `search-subdir`, `find` command is run simultaneously (but at most `--nproc` sessions at a time).
* Filtering criteria
  * Only regular files (not directories) are included.
  * Value of `--mtime` option, specified in command line, is used for `-mtime` option of `find`.
    * For example, running with `--mtime +5` only includes files with the interval between now and the last modification greater than 5 days.
    * `--mtime -10` only includes files with the interval between now and the last modification less than 10 days.
  * Value of `--size` option, specified in command line, is used for `-size` option of `find`.
    * For example, running with `--size +500M` only includes files with size greater than 500 megabytes.
  * Not specifying `--mtime` or `--size` imposes no restriction on modification time or file size respectively.
* Results
  * Results are stored in a new directory (referred to as `result-topdir`).
  * Name of `result-topdir` is automatically set as "storagemonitor_{datestr}_mtime_{args.mtime}_size_{args.size}"
  * `result-topdir` is created under the directory specified by `--outdir-topdir` (current working directory by default).
  * `result-topdir` contains follwing files and directories:
    * args.json : shows command-line arguments used at runtime
    * logs : not used currently
    * tmpfiles : all output files are saved here. One file for each `search-subdir` will be created.

### subcommand `interim`
* Create a summary of all tmpfiles which currently exist. (A session searching over `/home/users` usually takes more than several days to finish completely.)
* Usage
  * It takes only one positional argument. Example usage:
    ```
    python3 storage_watchdog.py interim <result-topdir>
    ```
  * `result-topdir` in the above command indicates the output directory created by `run` subcommand.
* It creates a subdirectory named `interim_results` under the `result-topdir`. Under `interim_results`, a subdirectory named as timestamp is created. (referred to as `interim-instance-topdir`)
* Entries of all tmpfiles are grouped by owner, and one file for each owner ID is created under `interim-instance-topdir`.
* A file named `_SIZE_BY_USER.tsv.gz` will be created under `interim-instance-topdir`, which contains sum of sizes of all files for each user. An example of its contents looks like:
  ```
  $ zcat _SIZE_BY_USER.tsv.gz
  user1    292463.637 GB
  user2    176901.701 GB
  user3    102654.364 GB
  ```

***

# rstudio server launcher
## Scripts
- All scripts can be run with "-h" option to show help message.

- [rstudio/download_install.sh](rstudio/download_install.sh)
  - prerequisite: wget, rpm2cpio, cpio (probably installed on CentOS)
  - Arguments
    - --rpmfile : (optional) Path to local rpm file, or remote file url. Default is url for 1.4.1717 version. This version was tested for quite a long time and felt to be stable.
    - --outdir : (optional) The directory where Rstudio file tree will be written. Default is the current working directory.
  - What it does
    - Downloads Rstudio server rpm file, if one is not already downloaded. Then, extracts files from the rpm.
    - In the target directory (--outdir argument), a new directory named `usr` will be created, where Rstudio files are contained.

- [rstudio/run_after_env_creation.sh](rstudio/run_after_env_creation.sh)
  - What it does: Modification of installed conda environment, which includes:
      - Writing a custom-made `Rprofile.site` file
        - This creates a user-specific R package installation directory and adds it to the library trees.
      - Writing a custom-made `Renviron.site` file
        - This creates **RETICULATE_PYTHON** environment variable, required for running reticulate package.
      - Modifying `Makeconf` file
        - This forces R to use C libraries installed within conda environment, facilitating new package installation.
  - Arguments
    - --condapf : Conda environment directory path

- [rstudio/run_conda_rstudio.sh](rstudio/run_conda_rstudio.sh)
  - What it does: Launches an rstudio server instance using a specific conda environment.
  - ***Must be run with root previlege!!***
  - Arguments
    - --port : Set an appropriate port number
    - --workingdir : This need not be created in advance. If already existing, the existing directory is deleted, then a new one with the same name is created.
    - --condapf : Conda environment directory path (e.g. `/path/to/miniconda3/envs/myenv`)
    - --rserverdir : Path to the rstudio server directory. This should look like: `/path/to/rstudio-install-dir/usr/lib/rstudio-server`

## TIPS
- 1.4.1717 works! 1.4.1725 easily fails!

## How to setup
1. Download and extract Rstudio server rpm file using [rstudio/download_install.sh](rstudio/download_install.sh).
   - You can specify url of rpm file of a specific version with "--rpmfile" option.
   - Links for rstudio rpm files can be found from https://global.rstudio.com/products/rstudio/older-versions/
   - Example
     ```
     # bash script
     # Suppose you are currently at the root of this repository
     
     rstudiodir=/where/to/install/rstudio_server
     mkdir $rstudiodir
     ./rstudio/download_install.sh --outdir $rstudiodir
     ```
2. Create a conda environment which contains R and R packages.
3. Execute [rstudio/run_after_env_creation.sh](rstudio/run_after_env_creation.sh) to modify the conda environment.
   - Example
     ```
     # Continued from the above example code
     
     # Suppose miniconda3 was used and the name of env is "condaR"
     condapf=/path/to/miniconda3/envs/condaR
     ./rstudio/run_after_env_creation.sh --condapf $condapf
     ```
 4. Run Rstudio server with [rstudio/run_conda_rstudio.sh](rstudio/run_conda_rstudio.sh)
    - Must be run with root previlege.
    - The path to rstudio server directory will be `<rstudiodir>/usr/lib/rstudio-server`. \<rstudiodir\> is the argument used when running [rstudio/download_install.sh](rstudio/download_install.sh)
    - Example
      ```
      # Continued from the above example code
      
      rserverdir=${rstudiodir}/usr/lib/rstudio-server
      workingdir=/path/to/rstudio/workingdir
      ./rstudio/run_conda_rstudio.sh \
        --port 12345 \
        --workingdir $workingdir \
        --condapf $condapf \
        --rserverdir $rserverdir
      ```
6. Login to Rstudio server from remote host