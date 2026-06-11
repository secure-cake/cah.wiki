Most customer (internal or external) incident-response engagements begin with a "scoping call," a conversation to ask pertinent questions about the current situation, investigation, environment, etc. I do not like to use an entirely structured Q&A form for this. I like to let the customer tell me their story, then fill-in-the-blanks dynamically based on that story. 

What follows are some general guidelines and/or things I don't want to forget to ask!

***
### Scoping Q&A List - General Situational Awareness
* When/how did you become aware of this event (DATE/TIME)?
* Can you describe at a high-level the type and quantity of known impacted endpoints/identities/services?
* What are the primary operating systems and approximate quantity of endpoints in your environment? 
* Can you describe your organizational geographical distribution/physical locations? 
* Do you have and are you willing to share a basic network “diagram?”
* What identity provider/s do you use (AD, M365/Entra ID, Okta, etc.)?
* What endpoint security solutions do you use (AV, EDR, other)?
* What endpoint, identity, and network telemetry do you have (SIEM, Firewall, Network, etc.)? 
* What Remote Management & Monitoring (RMM) tools are expected/authorized in your environment?
* What responsive actions have you taken? (details please...at least at some point...oh, and CONFIRM!)
* Do you have cybersecurity insurance, IR retainer, third-party legal counsel?

### Other Things to Consider
* Do you have any established/documented procedures for incident containment/eradication (endpoint isolation, identity isolation, etc.)?
* For product XYZ (EDR or RMM or GPO or SIEM...etc.), who is the internal Subject Matter Expert (SME)?
* For product XYZ, do you have active vendor support (vendor SME)?
* Can we consider using/deploying additional tools (triage-collector, alternate/additional EDR, etc.)?
* Do we need to be conscious of potential litigation (chain-of-custody, privileged & confidential communications, etc.)?


