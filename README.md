# MANTIS Background traces

[![Part of MANTIS](assets/part-of-mantis.svg)](https://github.com/netgroup/mantis-framework)
[![Captures: 6](https://img.shields.io/badge/captures-6-d73a49)](#whats-inside)
[![Packets: 205,748](https://img.shields.io/badge/packets-205%2C748-8250df)](#whats-inside)
[![system: Windows 11](https://img.shields.io/badge/system-Windows_11-0078d4)](#whats-inside)

This dataset contains everyday network traffic from a Windows 11 virtual machine: email, calls, and web browsing. Mix it with malware traffic to create realistic traces.

It is part of [MANTIS](https://github.com/netgroup/mantis-framework), a set of tools for generating network traffic datasets from malware samples.

[Use the dataset](#use-the-dataset) · [What's inside](#whats-inside) · [How it was made](#how-it-was-made) · [Download everything](#download-everything)

## Use the dataset

[![Three traces are chosen from a list and mixed into one labeled trace.](assets/mixer.svg)](https://github.com/netgroup/mantis-mixer)

The easiest way is the [MANTIS Mixer](https://github.com/netgroup/mantis-mixer). It lists the captures of this dataset, downloads only the ones you choose, and mixes them with captures from the other MANTIS datasets. You get one PCAP file and a CSV file with a label for each packet.

You don't need to clone this repository to use the Mixer.

## What's inside

| Capture | Activity | Duration | Packets |
| --- | --- | ---: | ---: |
| [`outlook-background`](traces/outlook-background.pcap) | Outlook | 63 s | 4,483 |
| [`skype-background`](traces/skype-background.pcap) | Skype | 78 s | 14,756 |
| [`teams-background`](traces/teams-background.pcap) | Microsoft Teams | 54 s | 67,098 |
| [`web1-background`](traces/web1-background.pcap) | News site (New York Times) in Microsoft Edge | 41 s | 24,597 |
| [`web2-background`](traces/web2-background.pcap) | Video (YouTube) in Microsoft Edge | 56 s | 21,330 |
| [`web3-background`](traces/web3-background.pcap) | Online shopping (Amazon) in Microsoft Edge | 65 s | 73,484 |

The file [`repository-background.yaml`](repository-background.yaml) describes the captures for the Mixer, including the IP and MAC addresses of the machine and the gateway.

## How it was made

Each activity was performed on the same virtual machine and captured separately on 20 June 2024.

## Download everything

```bash
git clone https://github.com/netgroup/background-trace.git
```

## Other MANTIS datasets

- [**MANTIS-001**](https://github.com/netgroup/bazaar-2025-08-trace): Malware from the Bazaar collection, August 2025
- [**MANTIS-002**](https://github.com/netgroup/virussign-traces): Malware from the VirusSign collection, June 2024

## Paper and citation

MANTIS is described in the manuscript *Accurate Attribution of Malware Network Traffic for Evolving Security Datasets*. The link will be added when a public version is available. To cite MANTIS, use the [BibTeX entry in the main repository](https://github.com/netgroup/mantis-framework#paper-and-citation).

## Contributors

MANTIS is developed at the CNIT NAM Lab and the University of Rome Tor Vergata.

- Lorenzo Bracciale ([@lorenzobracciale](https://github.com/lorenzobracciale))
- Giulio Sidoretti ([@giulio-sido](https://github.com/giulio-sido))
- Marco Calavaro ([@IlConteCvma](https://github.com/IlConteCvma))
- Eugenio Di Gaetano ([@EugenioDiGaetano](https://github.com/EugenioDiGaetano))
- Andrea Mayer ([@skorpion17](https://github.com/skorpion17))
- Stefano Salsano ([@StefanoSalsano](https://github.com/StefanoSalsano))
- Giuseppe Bianchi
- Pierpaolo Loreti ([@pierpaolo-loreti](https://github.com/pierpaolo-loreti))

Questions? Write to [mantis-research@googlegroups.com](mailto:mantis-research@googlegroups.com).
