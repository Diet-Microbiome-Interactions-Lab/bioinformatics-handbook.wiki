# What even is a command line?
Back in the day, people didn't have fancy monitors to interface, or talk to, the computers. Instead, they first used punch cards, and the code was not changeable after you fed those into the system. Later on came the command line, which is a way to talk to the computer via letters, words, and strings of words. See [one perspective of the history of the command line](https://www.freecodecamp.org/news/the-command-line-1fdbc692b3bf/) if you want to know more.
For our purposes, we use the command line to *remote*, or connect from afar, to a different computer. In our lab, we often connect to the Negishi cluster, which is where we do complex bioinformatics work.

## StIn, StOut, and StdErr
stdin (standard input): This is how a program takes input, like when you type something into the terminal and press Enter.  
stdout (standard output): This is where a program sends its results, usually shown as text on your screen.  
stderr (standard error): This is where error messages go if something goes wrong, so they don't get mixed up with the normal output.  

# What is a compute cluster?
There's lots of information on what a compute cluster is, and I suggest you do some reading. For the sake of this, a compute cluster is a bunch of connected computers that have a ton of power and allow us to do high-scale analyses much faster than our personal computers would allow. At Purdue, and in our lab, we use the [Negishi cluster](https://www.rcac.purdue.edu/compute/negishi). Honestly, you should read through all of that documentation before you log in. But I'll give you a little crash course of the things you need to know.
## What are the basic components of a compute cluster?
Given a compute cluster is just a series of connected computers with shared resources, it makes sense that the components, or parts, of a compute cluster are essentially the same as in any computer. There are 3 main parts that you need to be aware of as a computational biologist:
1. **Threads**. Threads are the smallest unit of processing that a CPU can handle. They represent a sequence of instructions that can be executed independently. **Multithreading**: Modern CPUs can execute multiple threads simultaneously, enabling parallel processing within a single node. **Relation to Cores**: Each CPU core can handle one or more threads, depending on whether it supports hyper-threading or similar technologies. So specifying a amount of threads a program uses is one of the most important parameters you'll need to change.
2. **RAM**: Random Access Memory; the temporary memory used by nodes to store and quickly access data during computations. Essential for handling large datasets and complex operations typical in computational biology. Affects the speed and efficiency of tasks, as insufficient RAM can lead to slower performance or job failures. Say you're working with a large fastq file that is 10GB. You could analyze this in several ways, but 1 would be to read the file 1 line at a time and do a computation using 1 thread. But you could also use 16 threads and open the file 16 lines at a time and do the computation on each of the 16 lines with a corresponding thread, making the analysis 16x faster. Well, the analysis will be faster but it requires 16X more memory. If each fastq line was 1Gb long, the first method (1 line at a time) would require 1GB while the second method would require 16GB. If the machine didn't have 16GB of memory, it would fail to do the computations due to a OOM, or Out Of Memory error.
3. **Nodes**: A node is a single computing unit within the cluster. Each node functions as an individual computer with its own processor(s), memory, and storage. Types: **Head Node**: Manages the cluster, schedules jobs, and allocates resources to compute nodes. This is also called the **login node**, because when you login to Negishi, this is the type of node, or computer, you log onto. **Compute Nodes**: Perform the actual calculations and processing tasks. When you run a program on the command line in Negishi, if you don't invoke, or call, *sbatch*, you're not actually using a Compute Node. In this case, you're running the program on the Login Node. **Communication**: Nodes communicate through a high-speed network to share data and distribute workloads.

# Main locations on Negishi
There are 3 main places that you will navigate on Negishi, each with their own use.
1. **/home/\<USERNAME\>/**: This location has 25Gb of memory and you **should not** do any work here. This is for configuration files, environments, and other personal files you might want stored. This location is **only accessible to you**.
2. **/scratch/negishi/\<USERNAME\>/**: This is what we call *scratch* space, which allows up to 200TB of data. But, **the data gets deleted every 60 days!!!**. This is not meant to be a place where data is stored long term. This space is where you should spend most of your time working. The workflow goes like this, you do your analyses and troubleshooting and what not in scratch, and once you hit a checkpoint, or have data you want saved, you then copy it over to the depot (see number 3 below). Files are deleted after 60 days of their modification date. Thus, if you had a file saved for 30 days and then altered it, it would take 60 days from the alteration date for the file to be deleted. Like the home folder, this is only accessible to you.
3. **/depot/lindems/data/**: This is the shared data depot for all the data in the Lindemann lab. Everyone in the Lindemann lab has access to these files. There is 5TB of data available for storage, and it lives (theoretically) forever. Any sequencing data, any analyses, any work that needs to be stored, that comes here. You generally do not do your work on the depot (that is for the scratch space), you copy over your results and evidence of work to the depot.
4. **Fortress**: This is for long-term storage that works on a tape drive. Once the depot gets full, we can move stuff onto the HSI/Fortress long-term tape drive. Most people do not need to worry about this, as Dane, or another data manager facilitates moving data to long-term storage. But, [here's my information on Fortress](https://www.rcac.purdue.edu/storage/fortress) if you want to learn more!

# Important default files to know about on Negishi
## ~/.bash_history
A configuration file for the Bash shell that is executed whenever a user logs in to a shell session. Used to set up the user's environment, such as defining environment variables, setting the PATH, and running startup scripts. This is located in the user's home directory (~).
## ~/.bash_profile
A file that stores the history of commands a user has executed in the Bash shell. Located in the user's home directory (~) as a plain text file. Helps users recall and reuse previous commands by using history navigation features (e.g., history command or arrow keys). The number of stored commands is controlled by the HISTSIZE and HISTFILESIZE environment variables.

# Logging in to Negishi
You should login to Negishi using SSH, which is a program that stands for Secure SHell. SSH is a program that is default on the terminal in macs. `$ ssh <USERNAME>@negishi.rcac.purdue.edu`

# Loading in modules
<img width="1275" alt="Screenshot 2025-03-18 at 1 35 34 PM" src="https://github.com/user-attachments/assets/955e4664-0b97-4cfe-b11c-3e59c1ee9c6c" />


# Editing my first file
When I first started using the terminal, I was pretty uncomfortable not having a GUI (graphical user interface). This made me a n00b. Without your Finder or File Explorer apps, you'll need to learn how to navigate to different folders, viewing files, edit files, and execute programs. What you want to do is put your hood up and enter hacker mode, or be like Case from Neuromancer and Jack In to the net and start net-running. So how do you get started?
First, I recommend getting yourself used to based commands like `cd`, and `ls`. Imagine cd stands for *change directory* and ls stands for **l**ist file**s**. If you can do the following 3 basic things, you can start cooking with fire.
1. Navigating to different folders. Couple things for you to know. First, the period character (.) is representative of your current folder, or directory. If I type `cd .` it is analogous to, "change directory to current directory". Kind of silly, but it's useful in other cases. Similarly, 2 period characters (..) refers to the parent folder, or directory. For example, if my current directory (or as we say, current working directory) is /home/ddeemer/files, the "." represents /home/ddeemer/files, and ".." represents /home/ddeemer. If I type `cd ..`, I change directories to the parent folder! Another cool thing: if I type `cd ~`, that takes me home! Lastly, be mindful of when to use the initial forward slash (/) when navigating and pointing to file and directories. If I start with a forward slash, such as `cd /home/ddeemer`, it what we can an **absolute path**, because the full directory I move to is specified. On the flip side, if my current directory was `/depot/lindems/data` and I wanted to go to my scratch by typing `cd scratch/ddeemer/` (notice the missing initial /), my terminal would try to navigate me to `/depot/lindems/data/scratch/ddeemer`, which is wrong. I need to type `/scratch/ddeemer` to get to that location. On the other hand, if I had a folder in the depot called /dane/files, I could navigate their via `cd dane/files`, or even with `./dane/files` (remember, the . represents the current directory.
2. Viewing files. The command `ls` allows you to view the files, with the first positional argument being the location you want to view. By default, the first argument to ls is ".", which is why when you simply type `ls` you view the files in your current directory. Let's say you are in /home/ddeemer and you want to view a file in your scratch. **You don't need to navigate** there first. You can simply type `ls /scratch/ddeemer`. Or, if you want to view all the files in the parent folder, type `ls ..`. ls takes many parameters, but there are 3 I want you to know: -lah. The "l" stands for long, which lets you view the file in long format, the "a" shows all files, which includes "hidden" files. A hidden file is a file with a name that starts with a period (e.g., `.bash_history`), and they do not show up when you type ls unless the -a parameter is specified. Lastly, the "h" param means "human readable", which shows you the file size in human readable bytes. Try typing `ls` in your home directory, then try `ls -lah` and see how it is different. By the way, the order of the params doesn't matter (you could type `ls -ahl` and the same output would show up.
3. Editing files. This is where vim comes in.
vim is a program that allows you to edit files on the command line. To learn, [play this game that teaches you vim](https://vim-adventures.com/).
4. Executing programs. We will go over our first executable in a bit, so hold onto this thought.

## Lindemann Homework (2.1)
First assignment: navigate to the Lindemann depot (/depot/lindems/data), your scratch (/scratch/negishi/\<USERNAME\>/), and your home directory (/home/\<USERNAME\>/). In each of these spots, create a new file called `<NAME>-flagpole.txt`. In the depot, put the name of your favorite food dish in the file.
*Hints*: Use the command `touch <FILENAME>` to create a new file without opening a text editor.

# Calling my first program on a compute cluster
Once you login to Negishi, you're essentially remotely connected to and controlling a Linux (CentOS) computer with minimal programs downloaded. Imagine someone handing you an iPhone and there are no apps except the default. You can call, text, but you won't be able to SnapChat your homies. If I want to call a program, I need the computer to have access to it, much like downloading an app from the app store.

The people who run Negishi are awesome (shoutout the Purdue RCAC), and they download a lot of programs so us scientists do not need to. Take my word for it, but eventually you'll find out how annoying downloading some programs are. It's not always as easy as downloading an app from the app store; it can be like the wild west. Okay, how do I know what programs I do have access to? Type `module list`, and you'll see a list of *modules*, which are essentially libraries of programs you have access to. You can view all the available modules by typing `module spider`. This pulls up a list of files in what we call the *less view*. Since our mouse doesn't do much in the terminal, we use the space bar to scroll down a page, the "w" key to go up one (use `less --help` to see all the functionality).

Not to make things more complicated, but module spider does not show quite all of the available programs. Since so many bioinformaticians use the cluster, the folks at RCAC bundled a bunch of programs that we can access by typing `module load biocontainers`. Note: you can also type `ml biocontainers`, replacing module load with ml at your convenience. Once you load this, see how you current modules have changed via `module list`. You'll see biocontainers/default as the last module, which leads me to another tidbit: this is also called your software environment stack, or module environment stack. Say you load in 2 modules, or going with our iPhone example, 2 apps. In the terminal, your 2 modules may be have the same program, called analyze_fastq. When you try to execute that program, which one does it call? Well, whichever is higher in the stack. On your iPhone, you can resolve this by clicking the different app, even if they have the same name. But if you ask Siri, she'd need more information from you, or have to choose which app to open.

Once you've loaded in biocontainers, type `ml fastqc` and then `module list`. Now, you have access to the fastqc program! Whenever you work with a new program, **it is essential to understand it**, and the best way is by reading the help menu. It is common convention that each program shows you the help menu when you add the parameter `--help`, or `-h` after calling (AKA invoking) the program (AKA executable). Check out the help info from fastq: `fastqc --help`. One more thing - press the "tab" button to auto-complete an executables name. If I type `fast` and then "tab", it should auto-complete to "fastqc". Sometimes this does not autocomplete, and often it's either because the program isn't loaded in or because 2 programs share the same pattern. If I had 2 programs, fastqc and fast_aligner and typed `fast` and then tab, nothing would happen. But if I double-press tab, the standard output will show all the possible options, fastqc and fast_aligner.

# Working on Negishi
## Accounts
On Negishi, the Lindemann Lab has access to two different accounts by default: standby and lindems.
In SLURM, an account determines which computational resources a user can access and the priority of their jobs. Our lab has access to two main accounts for running jobs on the SLURM cluster:
1. standby – A general-use account with lower priority. Jobs submitted under standby may experience up to a 4-hour wait before execution, depending on cluster load.
2. lindems – A high-priority account that typically runs within 30 minutes, making it the preferred choice for time-sensitive computations.
Checking Account Usage
Since our lab has access to 64 threads, users should check current usage before submitting jobs to avoid unnecessary queue delays. You can do this using the following SLURM commands:
`squeue -A lindems`
This will display all jobs currently running or queued under lindems. If 64 cpus are being used, you must wait to run your job. Multiple people can use lindems at the same time though. For example, if John runs a job with 32 cpus, Mary has 32 cpus to run with the lindems account. She could use 20 cpus for a total usage of 52. Susy could then run a job with 14 cpus, for a grand usage of 64 cpus.

You can also check the status of your own jobs via:
`squeue -u $USER`
Note: the $USER is a special variable that tells the command line (i.e., bash) who you are!

## Databases
Our lab maintains a collection of shared databases located at:
`/depot/lindems/data/Databases`
These databases are available for all users, so you do not need to download, move, or copy them. Instead, simply reference them directly using the full path in your scripts and workflows.
When accessing a database, always use its absolute path. For example:
`/path/to/your/script --db /depot/lindems/data/Databases/database_name`
If you need a new database, place it in the /depot/lindems/data/Databases directory so it can be shared with the lab. Do not store personal copies elsewhere, as this leads to unnecessary duplication and wasted storage.
If you have any questions about database management, reach out before making any changes please!

## Basics of an environment
Pass
## Virtual Environments: Conda
Pass
## Virtual Environments: PIP
Pass
