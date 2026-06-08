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

NOTE: Ask instructor for the last digits of the Token
```
$ProgressPreference = 'SilentlyContinue'
Invoke-WebRequest -Uri https://artifacts.elastic.co/downloads/beats/elastic-agent/elastic-agent-9.3.3+build202604082258-windows-x86_64.zip -OutFile elastic-agent-9.3.3+build202604082258-windows-x86_64.zip 
Expand-Archive .\elastic-agent-9.3.3+build202604082258-windows-x86_64.zip -DestinationPath .
cd elastic-agent-9.3.3+build202604082258-windows-x86_64
.\elastic-agent.exe install --url=https://a9d10a058323477eb93caf2446a4a815.fleet.us-central1.gcp.cloud.es.io:443 --enrollment-token=WFFwTHJKMEJuV2h4Q2lZWkpLUUk6V3ZRSFBHcGtwYWJBVFhPVzJXX2p

```
