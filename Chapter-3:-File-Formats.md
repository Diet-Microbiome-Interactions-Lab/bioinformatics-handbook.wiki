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

## fasta file

There's a ton of documentation on the shape of a fasta file, which consists of a pattern of 2 repeating lines. Often, you'll want to verify that the file you are working with is indeed a fasta file. While there are many ways to do this, most of the time this does not involve manual verification.

Using the bioinformatics_tools package, here's how we can verify a fasta file:
```shell
pip install bioinformatics_tools
dane verify type: fasta file: myfile.fasta
```
A succeess or error message will tell you whether this file is indeed a fasta. If it is not, a verbose message will let you know where and/or why it is not a valid fasta file.


# Less Common File Formats
TBD

# Common D-MIL File Formats
Here is where we describe common file formats in our lab. These include files specific to our equipment, analyses, or other output. You don't necessarily need to know each of these file formats; just know the formats you are working with.

## Equipment files in 3248 & 3268
1. **Epoch Nucleotide Spectrum File (nickname)**  
   - This is where we describe the basics of it.  
   - [Link to an example](#)  
2. **Gas Chromatography Results file**  
   - This is where we describe the basics of it.  
   - [Link to an example](#)  

## 16S Sequencing
### Mothur-Specific
1. **.shared (nickname)**  
   - This is where we describe the basics of it.  
   - [Link to an example](#)  
2. **.taxonomy**  
   - This is where we describe the basics of it.  
   - [Link to an example](#)  
3. **.count**
   - This is where we we describe the basics of it.  
   - [Link to an example](#)  

