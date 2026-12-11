# Digital-Forensics-Analysis
Simulation of a Digital Forensics Incident and Response 
## Simulation Description:
#### HEB suffered a cybersecurity breach in which the suspect, Benjamin R. Brown, gained unauthorized access to its servers through an SQL injection attack and stole confidential customer data. Brown threatened to release one million customer records to the Dark Web if his monetary demands were not met. The purpose of this forensic investigation is to examine evidence from Brown’s computer and the three HEB servers, identify the malware, decrypt the customer data, and recover the kill-switch password to prevent further data exposure.

# Tools:
Yara: This is a pattern matching tool that helps malware researchers identify and classify malware. A user is able to create a rule, that consists as a set of strings and/or a boolean expression which then can be used to search files with the set pattern or keyword stated in the rule. In this lab I will be using it to find various parts of malware that has infected the server files. 
### Yara Rule example
   
```yara
rule Suspicious_IP_Found
{
    strings:
        $s1 = "68.191.149.136"

    condition:
        $s1
}
```
When this rule is executed in the command line, it will search the respective file for the IP address 68.191.149.136. 

Bstrings: bstrings is a command-line utility that extracts strings from files and directories during digital forensic investigations and malware analysis.
### Bstrings command prompt: 

```cmd

   bstrings.exe -f malware.exe -o output.txt

```
This command uses bstrings to extract strings from the malware executable.

Cutter: This application is a open-source graphical reverse-engineering platform powered by Rizin. This tool is able to reverse engineer executable files into C-like pseudocode using an integrated native Ghidra decompiler, which allows the user to examine strings, code functions, imports, and hex dumps.
UPX: The Ultimate Packer for eXecutables, is an open source executable packer. For this lab I will be unpacking UPX files in order to analyze the executable further.
PEiD: 


<img width="768" height="232" alt="image" src="https://github.com/user-attachments/assets/9139872b-45a0-4f33-b546-f1925f5eb47e" />
<img width="764" height="217" alt="image" src="https://github.com/user-attachments/assets/2cbc1ba1-9363-4bfe-9163-a89132806277" />



<img width="975" height="216" alt="image" src="https://github.com/user-attachments/assets/29ab7453-9577-4f29-a4de-e89dd7f68b1e" />
<img width="1383" height="214" alt="image" src="https://github.com/user-attachments/assets/8ef9282b-902d-4a1d-bc47-824bc11f0d66" />

Used a Yara64 to locate SQL injection in server 2

<img width="975" height="143" alt="image" src="https://github.com/user-attachments/assets/fd284ecf-1e64-446d-9ca1-8b05ead32a85" />

I used Yara64 to locate the suspicious IP address found in server 2 inside server 1

<img width="767" height="628" alt="image" src="https://github.com/user-attachments/assets/870ae9da-af44-4792-a9c2-8ef980e00c96" />

Used Bstrings to read malware output and find the suspicious URL

<img width="975" height="145" alt="image" src="https://github.com/user-attachments/assets/0db6b39f-1bc0-4d41-905d-120c76cd1db7" />

Used PEiD to find UPX execute in Brown's profile.



<img width="1635" height="223" alt="image" src="https://github.com/user-attachments/assets/c6d6038a-0e04-4df3-8ade-77b058d07f07" />


Created an unpacked version of the UPX file in command prompt. 

 <img width="975" height="518" alt="image" src="https://github.com/user-attachments/assets/a224e084-8f06-419b-b003-4fe93cdfcac9" />

Objective: find the pin in the unpacked UPX file.
Use Cutter to analyze the data

<img width="945" height="397" alt="image" src="https://github.com/user-attachments/assets/707410f4-cacf-4c97-9436-99babe8d3fa5" />

Successful input of the after executing the UPX file and inputting the pin.

<img width="995" height="348" alt="image" src="https://github.com/user-attachments/assets/18b35c73-8841-48a8-805c-683434593938" />

Created Yara rule to fine XOR file location in server 3, which included an encrypted data file.

<img width="855" height="1241" alt="image" src="https://github.com/user-attachments/assets/68fe752c-6b41-4f80-9be4-16743bad79df" />

decrypted data file

<img width="975" height="535" alt="image" src="https://github.com/user-attachments/assets/889e1ec4-9932-4fd5-96bb-5b6d3ce3f986" />

<img width="975" height="550" alt="image" src="https://github.com/user-attachments/assets/5f919ae0-5e4e-4d76-bd6d-8a4f1839af30" />


Successful entering of kill-switch



