# Bede

Bede is a supercomputer, otherwise known as an HPC systems, run by the N8 group of research intensive universities in the north of England, on behalf of EPSRC, and hosted at Durham University.

The system has a specialist architecture, optimised for large memory problems on GPUs and for multi-node multi-gpu programs. This has a range of applications in Machine Learning and Imaging.

Feel free to add items of concern to the Github issues section.


Please note that the system is still under active development, and so some functionality may temporarily break.

## Hardware

The system is based around the IBM POWER9 CPU and NVIDIA Tesla GPUs. Connectivity within a node is optimised by both the CPUs and GPUs being connected to an NVIDIA NVLink 2.0 bus, and outside of a node by a dual-rail Mellanox EDR InfiniBand interconnect allowing GPUDirect RDMA communications (direct memory transfers to/from GPU memory).

Together with IBM's software engineering, the POWER9 architecture is uniquely positioned for:

* Large memory GPU use, as the GPUs are able to access main system memory via POWER9's large model feature.
* Multi node GPU use, via IBM's Distributed Deep Learning (DDL) software.

There are:

* 2x "login" nodes, each containing:
  * 2x POWER9 CPUs @ 2.4GHz (40 cores total and 4 hardware threads per core), with NVLink 2.0
  * 512GB DDR4 RAM
  * 4x Tesla V100 32G NVLink 2.0
  * 1x Mellanox EDR (100Gbit/s) InfiniBand port

* 32x "gpu" nodes, each containing:
  * 2x POWER9 CPUs @ 2.7GHz (32 cores total and 4 hardware threads per core), with NVLink 2.0
  * 512GB DDR4 RAM
  * 4x Tesla V100 32G NVLink 2.0
  * 2x Mellanox EDR (100Gbit/s) InfiniBand ports

* 4x "infer" nodes, each containing:
  * 2x POWER9 CPUs @ 2.9GHz (40 cores total and 4 hardware threads per core)
  * 256GB DDR4 RAM
  * 4x Tesla T4 16G PCIe
  * 1x Mellanox EDR (100Gbit/s) InfiniBand port

The Mellanox EDR InfiniBand interconnect is organised in a 2:1 block fat tree topology. GPUDirect RDMA transfers are supported on the 32 "gpu" nodes only.

Storage is provided by a 2PB Lustre filesystem capable of reaching 10GB/s read or write performance, supplemented by an NFS service providing modest home and project directory needs.


## Usage

Bede is running Red Hat Enterprise Linux 7 and access to its computational resources is mediated by the Slurm batch scheduler.

### Registering

Access to the machine is based around projects:

* To register a new project:
  * Principle Investigators at an N8 institution should see the advice &lt;here&gt;
  * Principle Investigators at other institutions should see the advice &lt;here&gt;

* To create an account to use the system:
  * Identify an existing project, or register a new one.
  * Create an EPCC SAFE account and login to the SAFE system at: https://safe.epcc.ed.ac.uk/
  * Once there, select "Project->Request access" from the web interface and then register against your project

### Login

Bede offers an SSH service running on host `bede.dur.ac.uk` (which fronts the two login nodes, `login1.bede.dur.ac.uk` and `login2.bede.dur.ac.uk`). SSH should be used for all interaction with the machine (including shell access and file transfer).

The login nodes are shared between all users of the service and therefore should only be used for light interactive work, for example: downloading and compiling software, editing files, preparing jobs and examining job output. Short test runs using their CPUs and GPUs are also acceptable.

Most of the computational power of the system is accessed through the batch scheduler, and so demanding applications should be submitted to it (see "Running Jobs").


### File Storage

Each project has access to the following shared storage:

* Project home directory (`/projects/<project>`)
  * Intended for project files to be backed up (note: backups not currently in place)
  * Modest performance
  * A default quota of 20GB

* Project Lustre directory (`/nobackup/projects/<project>`)
  * Intended for bulk project files not requiring backup
  * Fast performance
  * No quota limitations

By default, files created within a project area are readable and writable by all other members of that project.

In addition, each user has:

* Home directory (`/users/<user>`)
  * Intended for per-user configuration files.
  * Modest performance
  * A default quota of 20GB

Please note that, as access to Bede is driven by project use, no personal data should be stored on the system.

Current utilisation of a user's home directory can be found by running the `quota` command. Unfortunately, there is currently no equivalent for the project areas: please use `du -sh /projects/<project>` for now.


### Running Jobs

Access beyond the two login node systems should only be done through the Slurm batch scheduler, by packaging your work into units called jobs.

A job consists of a shell script, called a job submission script, containing the commands that the job will run in sequence. In addition, some specially formatted comment lines are added to the file, describing how much time and resources the job needs.

Resources are requested in terms of the type of node, the number of GPUs per node (for each GPU requested, the job receives 25% of the node's CPUs and RAM) and the number of nodes required.

There are a number of example job submission scripts below.

#### Requesting resources

##### Part of, or an entire node

Example job script for programs written to take advantage of a GPU or multiple GPUs on a single computer:
```
#!/bin/bash

# Generic options:

#SBATCH --account=<project>  # Run job under project <project>
#SBATCH --time=1:0:0         # Run for a max of 1 hour

# Node resources:
# (choose between 1-4 gpus per node)

#SBATCH --partition=gpu    # Choose either "gpu" or "infer" node type
#SBATCH --nodes=1          # Resources from a single node
#SBATCH --gres=gpu:1       # One GPU per node (plus 25% of node CPU and RAM per GPU)

# Run commands:

nvidia-smi  # Display available gpu resources

# Place other commands here

echo "end of job"
```


##### Multiple nodes (MPI)

Example job script for programs using MPI to take advantage of multiple CPUs/GPUs across one or more machines:
```
#!/bin/bash

# Generic options:

#SBATCH --account=<project>  # Run job under project <project>
#SBATCH --time=1:0:0         # Run for a max of 1 hour

# Node resources:

#SBATCH --partition=gpu    # Choose either "gpu" or "infer" node type
#SBATCH --nodes=2          # Resources from a two nodes
#SBATCH --gres=gpu:4       # Four GPUs per node (plus 100% of node CPU and RAM per node)

# Run commands:

bede-mpirun --bede-par 1ppc <mpi_program>

echo "end of job"
```

The `bede-mpirun` command takes both ordinary `mpirun` arguments and the special `--bede-par <distrib>` option, allowing control over how MPI jobs launch, e.g. one MPI rank per CPU core or GPU.

The formal specification of the option is: `--bede-par <rank_distrib>[:<thread_distrib>]` and it defaults to `1ppc:1tpt`

Where `<rank_distrib>` can take `1ppn` (one process per node), `1ppg` (one process per GPU), `1ppc` (one process per CPU core) or `1ppt` (one process per CPU thread).

And `<thread_distrib>` can take `1tpc` (set `OMP_NUM_THREADS` to the number of cores available to each process), `1tpt` (set `OMP_NUM_THREADS` to the number of hardware threads available to each process) or `none` (set `OMP_NUM_THREADS=1`)

Examples:
```
# - One MPI rank per node:
bede-mpirun --bede-par 1ppn <mpirun_options> <program>

# - One MPI rank per gpu:
bede-mpirun --bede-par 1ppg <mpirun_options> <program>

# - One MPI rank per core:
bede-mpirun --bede-par 1ppc <mpirun_options> <program>

# - One MPI rank per hwthread:
bede-mpirun --bede-par 1ppt <mpirun_options> <program>
```

##### Multiple nodes (IBM PowerAI DDL)

IBM PowerAI DDL (Distributed Deep Learning) is a method of using the GPUs in more than one node to perform calculations. Example job script:
```
#!/bin/bash

# Generic options:

#SBATCH --account=<project>  # Run job under project <project>
#SBATCH --time=1:0:0         # Run for a max of 1 hour

# Node resources:

#SBATCH --partition=gpu    # Choose either "gpu" or "infer" node type
#SBATCH --nodes=2          # Resources from a two nodes
#SBATCH --gres=gpu:4       # Four GPUs per node (plus 100% of node CPU and RAM per node)

# Run commands:

# (assume IBM Watson Machine Learning Community Edition is installed
# in conda environment "wmlce")

conda activate wmlce

bede-ddlrun python $CONDA_PREFIX/ddl-tensorflow/examples/keras/mnist-tf-keras-adv.py

echo "end of job"
```

## Software

### Environments

There are a number of conflicting software environments being tested on Bede. There are:

* The original OCF-provided module set (currently the default, and not recommended).
* Easybuild: experimenting with chaining multiple easybuild installations so that there can be a central, institutional, project, user installs. To switch to this, execute: `echo easybuild > ~/.application_environment` and then login again.
* Spack: experimenting with chaining multiple spack installations so that there can be a central, institutional, project, user installs. To try this, execute: `module load spack/central`
* Builder: a polaris-style collection of modules, where libraries auto-select the most appropriate flavour based on other modules loaded. To try this, execute: `echo builder > ~/.application_environment` and then login again.

In each case, but most usefully for Easybuild and Spack, the opportunity arises for projects and users to have their own installation which supplements the central one. In this way, the centre can concentrate on providing core software of general use and allows projects and users to concentrate on specialist software elements that support their work.

To do this:

#### Easybuild

The central Easybuild modules are available when a user executes the following command and then logs in again:
```
echo easybuild > ~/.application_environment
```

A user can create their own Easybuild installation to supplement (or override) the packages provided by the central install by:
```
echo 'export EASYBUILD_INSTALLPATH=$HOME/eb' >> ~/.bash_profile
echo 'export EASYBUILD_BUILDPATH=/tmp' >> ~/.bash_profile
echo 'export EASYBUILD_MODULES_TOOL=Lmod' >> ~/.bash_profile
echo 'export EASYBUILD_PARALLEL=8' >> ~/.bash_profile
echo 'export MODULEPATH=$HOME/eb/modules/all:$MODULEPATH' >> ~/.bash_profile
```

Login again, and then:
```
wget https://raw.githubusercontent.com/easybuilders/easybuild-framework/develop/easybuild/scripts/bootstrap_eb.py
python bootstrap_eb.py $EASYBUILD_INSTALLPATH
```

Verify install by checking sensible output from:
```
module avail   # should show an EasyBuild module under user's home directory
module load EasyBuild
which eb       # should show a path under the user's home directory
```

Software can now be installed into the new Easybuild area using `eb <package>`

Project Easybuild installations can be created using a similar method. In this case, a central module to add the project's modules to a user's environment is helpful, and can be done on request.


#### Spack

The central Spack software is available when a user executes the following command:
```
module load spack
```

A user can create their own Spack installation to supplement (or override) the packages provided by the central install by:
```
git clone https://github.com/spack/spack.git $HOME/spack
export SPACK_ROOT=$HOME/spack
source $SPACK_ROOT/share/spack/setup-env.sh

cat > $SPACK_ROOT/etc/spack/upstreams.yaml <<EOF
upstreams:
  spack-central:
    install_tree: /opt/software/spack/opt/spack
    modules:
      tcl: /opt/software/spack/share/spack/modules
EOF
```

Then finding and adding the compilers from the central install with:
```
spack find gcc

spack load gcc@8.4.0
spack compiler find
spack unload gcc@8.4.0

spack load gcc@10.2.0
spack compiler find
spack unload gcc@10.2.0
```

Software can now be installed into the new Spack area using `spack install <package>`

Project Spack installations can be created using a similar method. In this case, a central module to add the project's spack installation to a user's environment is helpful, and can be done on request.


### MPI

The main supported MPI on the system is OpenMPI.

For access to a cuda-enabled MPI:
* Easybuild environment: `module load OpenMPI/3.1.4-gcccuda-2019b`
* Builder environment: `module load gcc cuda openmpi`

### GCC

Please note that the default GCC provided by Red Hat Enterprise Linux 7 (4.8.5) is quite old and will not optimise for the POWER9 processor. Either use POWER8 tuning options or use a later compiler.

If you require a copy of GCC compiled with CUDA offload support, once can be found in the `builder` software environment:
```
echo builder > ~/.application_environment

(login again)

module load gcc/10.2.0
```

### IBM PowerAI and Watson Machine Learning Community Edition (wmlce)

IBM have done a lot of work to port common Machine Learning tools to the POWER9 system, and to take advantage of the GPUs abililty to directly access main system memory on the POWER9 architecture using its "Large Model Support".

This has been packaged up into what is variously known as IBM Watson Machine Learning Community Edition (wmlce) or the catchier name PowerAI.

Documentation on wmlce can be found here: https://www.ibm.com/support/pages/get-started-ibm-wml-ce

Installation is via the anaconda package management tool. First install anaconda (can be quite large - so using the /nobackup area):
```
cd /nobackup/projects/<project>

wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-ppc64le.sh
sh Miniconda3-latest-Linux-ppc64le.sh
conda update conda
conda config --set channel_priority strict
conda config --prepend channels https://public.dhe.ibm.com/ibmdl/export/pub/software/server/ibm-ai/conda/
conda create --name wmlce
```

Then login again and install wmlce (GPU version by default - substitute `powerai-cpu` for `powerai` for the CPU version):
```
conda activate wmlce
conda install powerai ipython
```

Running `ipython` on the login node will then allow you to experiment with this feature using an interactive copy of Python and the GPUs on the login node. Demanding work should be packaged into a job and launched with the `python` command.

If a single node with 4 GPUs and 512GB RAM isn't enough, the Distributed Deep Learning feature of PowerAI should allow you to write code that can take advantage of multiple nodes.
