## FAQ:
### Does this collect data?
- No. Only freshclam (ClamAV signature updater) collects some data for updating signatures.

### Is this just a another ClamAV wrapper?
- No. We wrap ClamAV, but that's not the only thing we've wrapped. I have my own things too. It's quite a complex project.

### How do I use it?
- Look the Installation from Wiki first [Installation](https://github.com/HydraDragonAntivirus/HydraDragonAV/wiki/Installation)

### How good is it?
- It's very good at static analysis, better than Dr.Web and Comodo, but Norton and Kaspersky are better than my product at static and dynamic analysis. In dynamic analysis, it is excellent at detecting unknown malware and clearly better than ClamAV in static analysis. ClamAV doesn't have dynamic analysis. It's the best Turkish and open source malware analysis product but it's very aggressive.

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