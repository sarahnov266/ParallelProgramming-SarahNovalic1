# ParallelComputing
# Lab 11 – Batch Schedulers: Bringing Order to Chaos

## 1. Introduction

In this lab, I worked with Slurm, which is a job scheduler. The main goal was to install and configure Slurm, run different jobs, and see how it works.

I also tested how the computer behaves when many processes use the CPU at the same time, both with and without Slurm.

## 2. My Computer and System

I used Ubuntu 24.04.4 LTS in WSL2 on my Windows computer.

My computer has the following specifications:

| Component | Information |
|---|---|
| Operating System | Ubuntu 24.04.4 LTS |
| Processor | AMD Ryzen 5 5625U |
| Physical cores | 6 |
| Threads per core | 2 |
| Total logical CPUs | 12 |
| RAM reported to Slurm | 7593 MB |
| Hostname | DESKTOP-6VCTQML |

I checked my CPU information using:

```bash
nproc
sudo slurmd -C
```

## 3. Installing and Configuring Slurm

First, I installed Slurm, MUNGE, and other required packages.

MUNGE is used by Slurm for authentication.

I tested MUNGE with this command:

```bash
munge -n | unmunge
```

The test was successful.

After that, I configured the `slurm.conf` file. I added my computer name, CPU information, memory, and partition settings.

Some important settings were:

```ini
ClusterName=localcluster
SlurmctldHost=DESKTOP-6VCTQML

SelectType=select/cons_tres
SelectTypeParameters=CR_Core
TaskPlugin=task/none

NodeName=DESKTOP-6VCTQML CPUs=12 Boards=1 SocketsPerBoard=1 CoresPerSocket=6 ThreadsPerCore=2 RealMemory=7593

PartitionName=debug Nodes=DESKTOP-6VCTQML Default=YES MaxTime=INFINITE State=UP
```

I started the MUNGE and Slurm services and checked if my node was available.

I used:

```bash
sinfo
```

The node was active and ready for jobs.

## 4. Compute Workload

For this part, I used the `compute.sh` script.

The script uses the `bc` program to calculate the value of pi many times. This calculation takes a lot of CPU resources.

I configured the script to use one node and four tasks:

```bash
#SBATCH -N 1
#SBATCH -n 4
#SBATCH -t 00:05:00
```

I submitted the script three times using:

```bash
sbatch compute.sh
```

The submitted jobs were:

| Job ID | Result |
|---|---|
| 17 | Started, then cancelled |
| 18 | Started, then cancelled |
| 19 | Started, then cancelled |

All three jobs started successfully. I could see the `bc` processes running and using CPU resources.

However, the calculations took too long and did not finish within five minutes. I cancelled the jobs manually after checking that they were running.

### Screenshots

![Compute job in queue](screenshots/02-compute-squeue.png)

![Compute processes in top](screenshots/04-compute-top-job9.png)

![Compute processes](screenshots/05-compute-top-job9.png)

![Multiple compute jobs](screenshots/06-compute-squeue-multiple.png)

## 5. Overload Workload

For this part, I used the `overload.sh` script.

The purpose of this script was to put a lot of work on the CPU.

My computer has 12 logical CPUs, so I configured the script to use 12 CPUs.

The important part of the script is:

```bash
#SBATCH -N 1
#SBATCH -n 12
#SBATCH -t 00:02:00

stress --cpu 12 --timeout 60s
```

I submitted the script three times.

The results were:

| Job ID | Result |
|---|---|
| 20 | Successful |
| 21 | Successful |
| 22 | Successful |

All three jobs finished successfully. Each test ran for approximately 58 seconds.

I also checked the running processes and saw 12 CPU workers. Each worker used around 97% CPU.

### Screenshots

![Overload job](screenshots/12-overload-squeue-job11.png)

![Stress processes](screenshots/15-overload-stress-process-job14.png)

![Finished overload job](screenshots/16-overload-squeue-finished-job14.png)

![12 CPU workers](screenshots/28-overload-12-cpu-workers-job21.png)

## 6. Running Without Slurm

Next, I wanted to see what happens when I run CPU-intensive programs without Slurm.

I opened two terminals and ran the same command in both:

```bash
stress --cpu 12 --timeout 120s
```

Each terminal started 12 CPU workers.

This means that up to 24 workers were running on a computer with only 12 logical CPUs.

Both tests finished successfully.

From this test, I could see that many processes can compete for CPU resources when there is no scheduler managing the jobs.

### Screenshot

![Two terminals running stress without Slurm](screenshots/32-direct-overload-two-terminals.png)

## 7. Interactive Jobs with salloc

I also tested interactive jobs using `salloc`.

First, I requested an allocation with this command:

```bash
salloc -N 1 -n 1 -t 0:05:00
```

After getting the allocation, I tested the CPU with two workers:

```bash
stress --cpu 2 --timeout 90s
```

Then I repeated the test with four workers:

```bash
stress --cpu 4 --timeout 90s
```

I checked the running processes and observed how much CPU they were using.

### Screenshots

![Test with 2 CPU workers](screenshots/18-salloc-stress-2-cpus.png)

![Test with 4 CPU workers](screenshots/19-salloc-stress-4-cpus.png)

## 8. What I Learned

During this lab, I learned how to:

- Install and configure Slurm.
- Configure MUNGE authentication.
- Submit jobs using `sbatch`.
- Check running jobs using `squeue`.
- Monitor CPU processes.
- Use `salloc` for interactive jobs.
- Run CPU stress tests using the `stress` command.
- Compare running jobs with and without a scheduler.

I noticed that the compute jobs needed more time to finish, while all three overload jobs finished successfully.

When I ran two stress tests without Slurm, both tests competed for the same CPU resources.

I also learned that Slurm helps organize jobs and makes it easier to manage computer resources.

## 9. Conclusion

This lab helped me understand how Slurm works and why job schedulers are useful.

I learned how to submit jobs, monitor them, and test CPU performance.

I also saw the difference between running jobs with Slurm and running them directly without a scheduler.

Overall, this was a useful exercise because I got practical experience with batch jobs and CPU resource management.
