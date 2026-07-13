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

### Elastic Agent Install Script
### Elastic Agent Deployment 

```
$ProgressPreference = 'SilentlyContinue'
Invoke-WebRequest -Uri https://artifacts.elastic.co/downloads/beats/elastic-agent/elastic-agent-9.4.3-windows-x86_64.zip -OutFile elastic-agent-9.4.3-windows-x86_64.zip 
Expand-Archive -path .\elastic-agent-9.4.3-windows-x86_64.zip -DestinationPath .
cd elastic-agent-9.4.3-windows-x86_64
.\elastic-agent.exe install --url=https://d75be3481cd44210a33430fac771bed0.fleet.us-east4.gcp.elastic-cloud.com:443 --enrollment-token=cnljb1I1OEI1MHh0c25sdXh2UGc6dDZ6N3Y3NG1nZGJKdkpydnZPWTFVdw==


```
