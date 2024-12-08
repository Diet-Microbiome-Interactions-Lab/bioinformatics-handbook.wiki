# File Formats
There are many different file formats commonly used in computational biology, so how do we tell what type a file is? Often, but not always, the extension of a file gives a clue to what the file format is. **Example.fastq** is most likely a fastq file, **Example.bed** appears to be a Browser Extensible Data format, and so on. But this is not always the case. Just because a file has a specific format **does not mean it is that format**. I could create a file called sample.fasta, but it could be any time, or even a binary file, if I wanted. This is all to say **file extensions are clues to the type of file**, but not deterministic.
But what do I mean by a *file format*? It's simply a file with content that follows a set of rules. For example, a fasta file is just a pattern of 2 repeating lines, one starting with a > character, and the next containing a series of letters in the set [A|T|G|C|N]. I often refer to a file of a specific pattern as its specific *shape*. We could have a .txt file, which specifies a plaintext file, but that doesn't know we understand the pattern, or shape, of the file. Say I wanted to create my own file type for my personal address book, should I define a new file extension? Not necessarily, but I could. Let's say I don't and I just want it to be a plaintext file (.txt). I might specify my **address file format** contains the follow pattern: each line contains first name, last name, and address separated by the pipe character (|).
```
addressbook.txt
dane|deemer|1 reindeer drive
joe|dirt|2 grove inn
```
I can call this my address file format, since I know and understand the repeating pattern. If I wanted to, I could change the extension as I saw fit, such as addressbook.adress

# Common File Formats
Here, I'm not going to explain each file format since there's ample documentation online for them. I'm just going to list them and say that you **really should** know each one of these file formats.
1. fasta
2. fastq
3. bam/sam
4. bed
5. vcf
6. All mothur-specific file formats


# Less Common File Formats
TBD