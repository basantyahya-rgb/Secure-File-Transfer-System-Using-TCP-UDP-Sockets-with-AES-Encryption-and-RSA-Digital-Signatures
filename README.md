

# **Assignment #3 - Cyber-Physical System Security (CPSS)**

# **CISC 821**





### **Student Name : Bassant Yehia Madkour**

### **Student Number : 20596362**





* #### **DESCRIPTION**



This assignment has 3 parts



Part 1:

\- TCP File Transfer

\- UDP File Transfer

\- Packet analysis using Wireshark



Part 2:

\- Integrity using SHA-256

\- Authenticity using RSA Digital Signatures

\- Signature verification at receiver side



Part 3:

\- Confidentiality using AES Encryption

\- Integrity using SHA-256

\- Authenticity using RSA Digital Signatures

\- Verification after decryption





* #### **REQUIREMENTS**



Python 3.10 or later



Required Python packages:



pip install pycryptodome



* **FILES INCLUDED**





1\. tcp\_file\_transfer.py

&#x20;  TCP file transfer implementation with:

&#x20;  - SHA256

&#x20;  - RSA Signature

&#x20;  - AES Encryption



2\. udp\_file\_transfer.py

&#x20;  UDP file transfer implementation



3\. sample\_file.txt

&#x20;  Sample input file for testing



4\. private.pem

&#x20;  RSA Private Key



5\. public.pem

&#x20;  RSA Public Key



6\. Assignment3\_CPS.docx

&#x20;  Assignment report



7\. README.txt

&#x20;  This file





* #### **HOW TO RUN - TCP PROGRAM**





Step 1:

Open Terminal #1



Run the server:



python tcp\_file\_transfer.py server 5000



Expected Output:



Server Mode Started

Listening on port: 5000

Waiting for client connection...



\--------------------------------------------------------



Step 2:

Open Terminal #2



Run the client:



python tcp\_file\_transfer.py client localhost 5000 sample\_file.txt



Expected Output:



Client Mode Started

Connecting to localhost:5000



Plaintext Size: ...

Encrypted Size: ...

Signature Size: ...

Payload Size: ...



File sent successfully.



\--------------------------------------------------------



Step 3:



Verify server output:



SIGNATURE VALID



File received successfully



* #### **HOW TO RUN - UDP PROGRAM**



Step 1:

Open Terminal #1



Run the UDP server:



python udp\_file\_transfer.py server 5000



\--------------------------------------------------------



Step 2:

Open Terminal #2



Run the UDP client:



python udp\_file\_transfer.py client localhost 5000 sample\_file.txt



\--------------------------------------------------------



Step 3:



Verify successful file reception on the server side.





* ###### **WIRESHARK CAPTURE**



TCP Capture Filter:



tcp.port == 5000



UDP Capture Filter:



udp.port == 5000



If both server and client are running on the same machine,

capture traffic using:



Npcap Loopback Adapter



To inspect transmitted data:



Right Click Packet

\-> Follow

\-> TCP Stream



or



Right Click Packet

\-> Follow

\-> UDP Stream







* #### **SECURITY FEATURES IMPLEMENTED**



Integrity:

\- SHA-256 Digest



Authenticity:

\- RSA Digital Signature

\- Signature Verification



Confidentiality:

\- AES Encryption (AES-CBC)



Verification:

\- Signature validation after decryption







* #### **USE OF AI TOOLS**



ChatGPT was used to clarify and troubleshoot

implementation issues and to know well what exactly I should add in the README file with the required.



Claude for report design



All coding, testing, debugging, packet captures,

and the final implementation was completed and verified

by me





