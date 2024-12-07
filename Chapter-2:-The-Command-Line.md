# What even is a command line?
Back in the day, people didn't have fancy monitors to interface, or talk to, the computers. Instead, they first used punch cards, and the code was not changeable after you fed those into the system. Later on came the command line, which is a way to talk to the computer via letters, words, and strings of words. See [one perspective of the history of the command line](https://www.freecodecamp.org/news/the-command-line-1fdbc692b3bf/) if you want to know more.
For our purposes, we use the command line to *remote*, or connect from afar, to a different computer. In our lab, we often connect to the Negishi cluster, which is where we do complex bioinformatics work.
# What is a compute cluster?
There's lots of information on what a compute cluster is, and I suggest you do some reading. For the sake of this, a compute cluster is a bunch of connected computers that have a ton of power and allow us to do high-scale analyses much faster than our personal computers would allow. At Purdue, and in our lab, we use the [Negishi cluster](https://www.rcac.purdue.edu/compute/negishi). Honestly, you should read through all of that documentation before you log in. But I'll give you a little crash course of the things you need to know.
## What are the basic components of a compute cluster?
Given a compute cluster is just a series of connected computers with shared resources, it makes sense that the components, or parts, of a compute cluster are essentially the same as in any computer. There are 3 main parts that you need to be aware of as a computational biologist:
1. **Threads**. Threads are the smallest unit of processing that a CPU can handle. They represent a sequence of instructions that can be executed independently. **Multithreading**: Modern CPUs can execute multiple threads simultaneously, enabling parallel processing within a single node. **Relation to Cores**: Each CPU core can handle one or more threads, depending on whether it supports hyper-threading or similar technologies. So specifying a amount of threads a program uses is one of the most important parameters you'll need to change.

# Main locations on Negishi
There are 3 main places that you will navigate on Negishi, each with their own use.
1. /home/<username>

# Important default files to know about on Negishi
## ~/.bash_history
A configuration file for the Bash shell that is executed whenever a user logs in to a shell session. Used to set up the user's environment, such as defining environment variables, setting the PATH, and running startup scripts. This is located in the user's home directory (~).
## ~/.bash_profile
A file that stores the history of commands a user has executed in the Bash shell. Located in the user's home directory (~) as a plain text file. Helps users recall and reuse previous commands by using history navigation features (e.g., history command or arrow keys). The number of stored commands is controlled by the HISTSIZE and HISTFILESIZE environment variables.