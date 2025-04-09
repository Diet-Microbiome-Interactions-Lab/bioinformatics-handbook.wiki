# Basic Principles of Computational Biology

## Where on My Computer Should I Work with Data?
One rule of thumb is to **never keep only one copy of data on your computer**, especially in local storage. If something happens to your computer—like an innocent coffee spill—that data is gone forever. 

It's okay to keep data on your local machine for quick access, but **it must also be backed up**. Using cloud storage solutions such as **BOX, OneDrive, Google Drive, or institutional storage** ensures your data is safe and accessible. Many research institutions provide secure storage options, including remote servers, which may be the best choice for sensitive data. 

### Best Practices for Data Storage:
- **Always have at least two copies**: One on your local machine for active work and another in a backup location (cloud, external drive, or a server).
- **Use version control for code**: GitHub, GitLab, or Bitbucket are great for keeping track of code changes.
- **For large datasets, consider high-performance computing (HPC) clusters**: If working on a system like Purdue’s Negishi, store data in designated research directories.

## How Should I Edit Files on My Computer?
IDEs (**Integrated Development Environments**) are software applications that help people write and manage code efficiently. They provide syntax highlighting, error checking, and debugging tools that make coding easier and more productive.

### Recommended IDEs:
- **[VS Code](https://code.visualstudio.com/)** (Recommended for the Lindemann Lab) – Lightweight, extensible, and supports many plugins.
- **[Sublime Text](https://www.sublimetext.com/)** – Fast and minimalist with good performance on large files.
- **[PyCharm](https://www.jetbrains.com/pycharm/)** – Best for Python development with advanced features.
- **Nano/Vim** – Command-line text editors, useful when working on remote servers.

Using an IDE helps with **error detection before execution**, saving time debugging code in **R, BASH, Python, or other languages**. Additionally, many IDEs integrate well with **Git for version control**.

## Vocabulary
Understanding key computational concepts is essential for working with data efficiently.

### Command Line Basics:
- **Tilde (~)**: Represents the home directory (`/home/<USERNAME>/`).
- **Absolute Path**: A file path that starts from the root directory (`/`) and specifies the exact location of a file or folder.
- **Relative Path**: A file path relative to the current working directory.
- **PWD (Print Working Directory)**: A command that displays your current location in the filesystem.
  ```bash
  $ pwd
  /home/username/project
  ```

### Working with Parameters:
- **Parameters (AKA "Params")**: Inputs provided to a function. For example, a function that capitalizes words might take the input word as a parameter.
  ```bash
  $ make_capital -i dane
  ```
  Here, `dane` is the parameter, and `-i` is the flag specifying the input.

- **Parameter Flags**: Command-line options that modify a program’s behavior. Flags can be:
  - **Short-form:** `-i`
  - **Long-form:** `--input`
  
- **Positional Parameters**: Arguments that must be given in a specific order because their meaning depends on their position.
  ```bash
  $ make_titlecase dane deemer
  Dane Deemer
  ```
  Here, the program assumes `dane` and `deemer` are the first and second parameters.

### File Management in Computational Biology:
- **File Extensions:**
  - `.fastq` / `.fasta` → Sequence data files.
  - `.csv` / `.tsv` → Tabular data.
  - `.bam` / `.sam` → Aligned sequencing reads.
  - `.sh` → Shell script files.
  
- **Common File Commands:**
  ```bash
  ls        # List files in a directory
  cd        # Change directory
  cp file1 file2  # Copy file1 to file2
  mv file1 new_location/  # Move a file
  rm file.txt  # Delete a file
  ```
### Additional Vocabulary:
- **Shebang (`#!`)**: The first line of a script (e.g., `#!/bin/bash`) that tells the system which interpreter to use.
- **Environment Variables**: Dynamic values in a shell that affect processes and program behavior (e.g., `$HOME`, `$PATH`).
- **Piping (`|`)**: A way to pass output from one command to another, allowing for streamlined data processing (e.g., `cat file.txt | grep keyword`).
- **Redirection (`>`, `>>`, `<`)**: Used to send command output to a file or take input from a file (e.g., `command > output.txt`).

---
By following these best practices and understanding these key concepts, you’ll be better equipped to work efficiently in computational biology!
