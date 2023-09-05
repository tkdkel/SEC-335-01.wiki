# Passive Recon
### Selecting a Company
For this activity we had to select a company that was:
* Medium in size
* Not a non-profit
* Not Champlain
We chose Hyperion.vip, which is a CS:GO cheating client. 

### Gathering Information
We gathered all the info we could about the organization based on its domain names and IP addresses.
1. Use theHarvester on your Kali box to gather info (no DNS options): `-d hyperion.vip -b all`
> You can put the output of this in a file using `> filename`
2. Make a list of all websites identified in your recon so far
3. Use [Netcraft](https://sitereport.netcraft.com/) to create a full site report

### Using Metagoofil
Metagoofil gives the ability to search and extract metadata from local files or files located in a web page. This metadata can give the pentester an insight into the persons, names, and emails leaked to these public documents, which can be valuable for social engineering attacks.
1. Update programs on your machine: `sudo apt-get update`
2. Install metagoofil: `sudo apt-get install metagoofil`
3. View metagoofil options with: `sudo metagoofil -h`
4. Make a directory for metagoofil's outputs: `mkdir metagoo_out`
5. Get files from your domain: `sudo metagoofil -d hyperion.vip -t php -l 10 -f metagoo_out/domainfiles.txt`
> Metagoofil will search a domain (-d) for public files of specified type (-t)
6. Create a bash file called download with `sudo touch download.bash` and edit it using `sudo nano download.bash`
7. Put the following into the bash script:
```
#!/bin/bash
input="/home/champuser/metagoo_out/domainfiles.txt"
counter=0
while read -r line
do
  curl "${line}" -o "/home/champuser/metagoo_out/${counter}"
  ((counter++))
done < "${input}"
```

### Metadata Extraction with ExifTool
ExifTool is an open-source tool for metadata extraction with support for several filetypes, including pdf and docx.
1. Install ExifTool: `sudo apt-get install exiftool`
2. Go to the metagoo_out directory with `cd`
3. Use ExifTool against one of the files: `sudo exiftool filename`
> You can also examine the metadata of all the files in the directory of a certain type with: `sudo exiftool *.php|more`