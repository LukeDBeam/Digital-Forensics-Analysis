# Digital-Forensics-Analysis
Simulation of a Digital Forensics Incident and Response 
## Simulation Description:
HEB suffered a cybersecurity breach in which the suspect, Benjamin R. Brown, gained unauthorized access to its servers through an SQL injection attack and stole confidential customer data. Brown threatened to release one million customer records to the Dark Web if his monetary demands were not met. The purpose of this forensic investigation is to examine evidence from Brown’s computer and the three HEB servers, identify the malware, decrypt the customer data, and recover the kill-switch password to prevent further data exposure.

## Tools:
Yara
Bstrings
Cutter
UPX
PEiD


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


<img width="975" height="145" alt="image" src="https://github.com/user-attachments/assets/f5f02f5a-8ef3-4da8-bb3a-ecddd7fe3ff0" />

Created an unpacked version of the UPX file in command prompt.

<img width="1635" height="223" alt="image" src="https://github.com/user-attachments/assets/c6d6038a-0e04-4df3-8ade-77b058d07f07" />


 then Used Cutter to analyze the data

 <img width="975" height="518" alt="image" src="https://github.com/user-attachments/assets/a224e084-8f06-419b-b003-4fe93cdfcac9" />





