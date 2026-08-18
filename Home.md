# Welcome to the "Clear and Harden" Wiki!

### Course Resources [USB Drive]: 
Presentations (PDF)<br />
Lab Guides (PDF)<br />
Command Cheat Sheets (PDF)<br />
Misc (As Needed)

Ubuntu Linux VM (OVA)<br />
W2K22 Analyst VM (OVA)<br />
Target VM (OVA)<br />

***

### Additional Resources/References (categorical):
[CAH Elastic Console](https://cake-labs.com/cah-elastic)<br />
[Linux Commands - Wiki](https://github.com/secure-cake/cah/wiki/Linux-Commands)<br />
[Windows Commands - Wiki](https://github.com/secure-cake/cah/wiki/Windows-Commands)<br />
Misc Links: <br />
[Outgoing Port Tester](https://portquiz.net)<br />
[Shodan - OSINT](https://shodan.io)<br />
[Leakix - OSINT](https://leakix.net)<br />
[Censys - OSINT](https://search.censys.io)<br />
[Browserling - Virtual Browser](https://browserling.com)<br />
[Overthewire - Learn Linux](https://overthewire.org)

### Elastic Agent Install Script
### Elastic Agent Deployment 

```
$ProgressPreference = 'SilentlyContinue'
Invoke-WebRequest -Uri https://artifacts.elastic.co/downloads/beats/elastic-agent/elastic-agent-9.5.1-windows-x86_64.zip -OutFile elastic-agent-9.5.1-windows-x86_64.zip 
Expand-Archive .\elastic-agent-9.5.1-windows-x86_64.zip -DestinationPath .
cd elastic-agent-9.5.1-windows-x86_64
.\elastic-agent.exe install --url=https://b5c87e58950344f6a5172d46ae0ef789.fleet.us-central1.gcp.cloud.es.io:443 --enrollment-token=enlLQ0Q2QUJLaXBrQW1abEhkM1E6anZxV2cwOTRETmRrNGg5VWpyZE5vZw==
```
