# Intro to HPC in the kleinman lab
This short tutorial will get you up and running to submit jobs on the cluster. 

# Table of Contents
1. [Intro to HPC](#intro-to-hpc)
2. [Login nodes](#login-nodes)
3. [Submitting jobs with SLURM](#Submitting-jobs-with-SLURM)

# Intro to HPC

* High-Performance Computing (HPC) refers to the use of powerful computing systems to process large datasets that require lots of computer resources. 
* In computational biology, HPC plays a crucial role in analyzing genomic data and conducting computational experiments that would be infeasible on a standard desktop computer. 
* HPC also gives us access to parallel processing and increased memory (RAM).


# Login nodes

* Login nodes are gateways to the HPC cluster, where users access the system to submit jobs, manage files, and interact with the cluster. 
* These nodes are designed for tasks such as submitting job scripts, compiling code, and performing file operations such as viewing and editing files. 
* Not intended for computationally intensive tasks. 
* Users typically log in to a login node using SSH (Secure Shell) and then submit their jobs to the compute nodes using a job scheduler like SLURM.

When you login to your account on HPC (such as hydra), you would do the following:

```
$ ssh michael.apost@hydra1.ladydavis.ca
```
You would of course replace `michael.apost` with your own username

# Submitting jobs with SLURM 

* SLURM (Simple Linux Utility for Resource Management) is a job scheduler used to manage and allocate resources on the HPC cluster. 
* To submit a job to the cluster, users create a job script containing SLURM directives that specify resource requirements, job options, and the commands to execute. 

## hello world script

Below is a basic "hello world" script using SLURM. Generate this file and name it `hello_world.sh`

```
#!/bin/bash
#SBATCH --job-name=hello_world
#SBATCH --output=%x.%j.out
#SBATCH --error=%x.%j.err
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --time=00:01:00
#SBATCH --mem-per-cpu=1GB 

echo "Hello, world!"

```

You will copy this code into a file, and then run the script as follows:

```
$ sbatch hello_world.sh
```

The `%x%` and `%j%` parts of your `--output` and `--error` parameters will substitute those values with the job name (in this case, `hello_world` which you have chose) and job ID (for example, `727372`, which is chosen by the SLURM scheduler)

```
hello_world.727372.err
hello_world.727372.out
```

You can now view the file `hello_world.727372.out`, and you will see that it has printed the text `Hello, world!`

```
$ cat hello_world.727372.out
Hello, world!
```

### Questions to answer:
* How much memory did you ask for in your job? Does this amount of memory make sense?
* How much time did you ask for in your job? Does this amount of time make sense?

## specifying input and output files

* by default, output is written to the file you have specified in "--output=", but you can also write to files explicitly within your script
* To prepare for the next script, create a file called `hello_world.txt`and put the following text into it:
```
Greetings to all beings on this planet!
```
* Now that we have generated the above txt file, Let's create a new script called `hello_world2.sh` as follows:

```
#!/bin/bash
#SBATCH --job-name=hello_world2
#SBATCH --output=%x.%j.out
#SBATCH --error=%x.%j.err
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --time=00:01:00
#SBATCH --mem-per-cpu=1GB 

# cat the file "hello_world.txt" and write it to newly generated file "output.txt"
cat hello_world.txt > output.txt
# add text to the file "output.txt" with ">>"
echo "Hello, world!" >> output.txt

```

* Why is the file "hello_world.727374.out" empty??

##  Cleaning up a bit
* My goodness! There are lots of log files being generated! That's hard to read. 
* lets remove all the log files we've generated so far
* Let's separate our scripts from our logs by creating a subdirectory "logs", and also specifying the paths for our output and error files in our SBATCH parameters.
* Then, run the "hello_world2" script, list the files in your `logs`, and look at their contents



