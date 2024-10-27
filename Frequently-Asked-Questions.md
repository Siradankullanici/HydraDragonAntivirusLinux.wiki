## FAQ:
### Does this collect data?
- No. Only freshclam (ClamAV signature updater) collects some data for updating signatures.

### Is this just a another ClamAV wrapper?
- No. We wrap ClamAV, but that's not the only thing we've wrapped. I have my own things too. It's quite a complex project.

### How do I use it?
- Look the Installation from Wiki first [Installation](https://github.com/HydraDragonAntivirus/HydraDragonAV/wiki/Installation)

### How good is it?
- It's very good at static analysis, better than Dr.Web and Comodo, but Norton and Kaspersky are better than my product at static and dynamic analysis. In dynamic analysis, it is excellent at detecting unknown malware and clearly better than ClamAV in static analysis. ClamAV doesn't have dynamic analysis. It's the best Turkish and open source malware analysis product but it's very aggressive.

### Why you switched to Linux again?
- It's open source so of course malware analysis tools prefer Linux. Even if ClamAV real-time protection only exist at UNIX like operating systems. Snort 3 only exists for UNIX like operating systems. CAPEv2 only exists at UNIX like operating systems. No need to compile python and easier to download somethings from (Configure, change source code, compile from source code with python) Linux when you do coding but if you know Windows very well that's not big problem until you realize these things. Of course I can create one .ps1 or .bat file to install everything but there no Snort 3 and Snort doesn't like Windows environment things, which you limit. I can of course port it but what about CAPEv2? It's dependencies fully based on Linux APIs etc. Okay you can create Sandbox and your antivirus in Windows too but it going to take more time. I also selected python for easy usage. Linux is not hard to learn and it's open source project. Too many people critique me due to developing this for Windows and they liked my Linux project (Even if it's sucks for me right now) but then I make it private because I don't want some kid to see my mail then public, so I lose his starts. Nobody uses ClamAV at Windows except you. ClamAV for Linux, Snort for Linux, CAPEv2 for Linux. Linux is open source. Linux have anti rootkit tools etc. So I need to switch Linux for easier usage, lack of support open source programs on Windows etc.

### Why does my antivirus detect this as malware?
- It's a false positive. It's containing the website, HIPS signatures without obfuscation. It's a fully open source product.

### Why is it so big?
- Because of website signatures, Ghidra, ClamAV and Java Installation. CAPEv2. Website signatures are not very effective but they can detect old and new viruses. Ghidra is for decompiling but takes too much space. Java Development Kit is for Ghidra. Llama3.2-1B and depencies make him so big. Note that it's a completely local and first endpoint open source antivirus.

### I get unexpected errors when using compiled YARA-X rules.
- I don't usually encounter this problem, please create an issue. It's probably due to new version of YARA-X.

### Supported Linux distribution versions?
- You can use anything you want but we recommend use Ubuntu 24.04.1 LTS

###  Minimum RAM?
- 8GB RAM is the minimum because I am using Llama3.2-1B locally. I strongly recommend 8GB RAM.

### Any sponsors or supporters?
- Yes, there are many supporters of this project in past. Xcitium (Comodo) has expressed interest in supporting this project by sending malware samples, and Cisco Talos ClamAV community projects.