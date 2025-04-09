# What Even is a Command Line?

Back in the day, people didn't have fancy monitors to interface, or talk to, the computers. Instead, they first used punch cards, and the code was not changeable after you fed those into the system. Later on came the command line, which is a way to talk to the computer via letters, words, and strings of words. The command line allows users to interact with a computer efficiently by typing text-based commands instead of using a graphical interface. See [one perspective of the history of the command line](https://www.freecodecamp.org/news/the-command-line-1fdbc692b3bf/) if you want to know more.

For our purposes, we use the command line to *remote*, or connect from afar, to a different computer. In our lab, we often connect to the Negishi cluster, which is where we do complex bioinformatics work.

---

## Standard Input, Output, and Error Streams

When working in a command-line environment, it's important to understand the three main data streams that programs use to communicate:

- **stdin (standard input):** This is how a program takes input, like when you type something into the terminal and press Enter.
- **stdout (standard output):** This is where a program sends its results, usually shown as text on your screen.
- **stderr (standard error):** This is where error messages go if something goes wrong, so they don't get mixed up with the normal output.

Understanding these streams is crucial when redirecting output, saving logs, or debugging scripts.

---

# What is a Compute Cluster?

A compute cluster is a group of connected computers that work together to perform large-scale computations. Instead of running complex analyses on a personal computer, scientists use clusters to distribute and parallelize tasks, making computations significantly faster and more efficient.

At Purdue, and in our lab, we use the [Negishi cluster](https://www.rcac.purdue.edu/compute/negishi). If you're going to be using it, you should read through all of the official documentation before logging in. However, here's a crash course on the essential components you need to understand.

---

## Basic Components of a Compute Cluster

A compute cluster consists of several key components that allow high-performance computing to take place:

1. **Threads:**
   - Threads are the smallest unit of processing that a CPU can handle.
   - Modern CPUs can execute multiple threads simultaneously through *multithreading*.
   - Each CPU core can handle one or more threads. When running a job, you often need to specify how many threads your program should use.

2. **RAM (Random Access Memory):**
   - This is the temporary memory used by nodes to store and quickly access data during computations.
   - Large datasets and computational tasks require a lot of RAM. If a task exceeds available RAM, it can crash with an *Out of Memory (OOM) error*.
   - Example: If you're processing a 10GB FASTQ file and decide to use 16 threads instead of 1, you'll need roughly 16× more RAM to keep up with the parallel processing.

3. **Nodes:**
   - A node is a single computing unit within the cluster.
   - **Head/Login Node:** Manages the cluster, schedules jobs, and is the first place you land when logging in.
   - **Compute Nodes:** These do the actual heavy lifting and run the jobs.
   - If you run a program without using `sbatch`, you're running it on the login node, which is not recommended.

---

# Main Locations on Negishi

When working on Negishi, you will primarily navigate three main locations, each with a specific purpose:

1. **`/home/<USERNAME>/`**
   - This has 25GB of storage and is meant for configuration files, environments, and personal scripts.
   - **Do not** run analyses here.
   - This location is private and only accessible to you.

2. **`/scratch/negishi/<USERNAME>/`**
   - This is the *scratch* space, allowing for up to 200TB of temporary storage.
   - Files in scratch are **deleted after 60 days of their last modification**.
   - Work here while running analyses, then transfer important results to permanent storage.

3. **`/depot/lindems/data/`**
   - This is the **shared** storage space for the Lindemann lab (5TB total).
   - Data here is preserved indefinitely (unless manually removed).
   - After finishing an analysis in scratch, move results here for long-term storage.

4. **Fortress (Long-Term Storage):**
   - Fortress is Purdue's tape-based archive system.
   - Used for deep storage beyond the depot’s capacity.
   - Most users don't need to worry about this, but if interested, check out [Fortress Documentation](https://www.rcac.purdue.edu/storage/fortress).

---

# Important Configuration Files on Negishi

Understanding default configuration files can make your workflow smoother:

- **`~/.bash_history`**
  - Stores a history of commands you've run in the terminal.
  - Use `history` to view past commands and `!<number>` to rerun a command.

- **`~/.bash_profile`**
  - A script that runs when you log in, setting up your environment.
  - Used to define aliases, paths, and environment variables.

---

# Logging into Negishi

You can log into Negishi using **SSH (Secure Shell)**, which allows remote access:

```bash
ssh <USERNAME>@negishi.rcac.purdue.edu
```

This will connect you to the **login node**, from which you can submit jobs to compute nodes.

---

# Loading Modules on Negishi

Negishi uses a **module system** to manage software installations. Instead of installing everything manually, you can load pre-installed software modules using:

```bash
module load <module-name>
```

To see available modules:

```bash
module spider
```

To list currently loaded modules:

```bash
module list
```

To unload a module:

```bash
module unload <module-name>
```

Modules allow you to access different versions of software without conflicts.

---

# Final Notes

Working on a high-performance computing (HPC) cluster like Negishi requires an understanding of:
- How to navigate directories efficiently.
- How to allocate resources (threads, RAM, nodes).
- Where to store data during and after analysis.
- How to interact with the system using SSH and modules.

If you're new to HPC, take time to explore Negishi's official documentation and experiment with basic commands before running large analyses. And, as always, **ask questions if you're unsure!**
