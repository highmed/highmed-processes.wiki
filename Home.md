# HiGHmed Process Plugins
This repository contains multiple [Data Sharing Framework (DSF)](https://github.com/highmed/highmed-dsf) process plugin used within the [HiGHmed consortium](https://www.highmed.org) and other organizations. For an overview on the DSF see our paper:
* H. Hund, R. Wettstein, C.M. Heidt, C. Fegeler, _Executing Distributed Healthcare and Research Processes – The HiGHmed Data Sharing Framework_, Stud Health Technol Inform, 278 (2021) 126-133, [doi:10.3233/SHTI210060](https://ebooks.iospress.nl/doi/10.3233/SHTI210060)

## Data Sharing
The data sharing process plugin can be used to collect openEHR patient data from multiple organization and combine the data set include record linkage to find duplicate patients at a central trusted third party. For additional information see our papers:
* R. Wettstein, H. Hund, C. Fegeler, O. Heinze, _Data Sharing in Distributed Architectures – Concept and Implementation in HiGHmed_, Stud Health Technol Inform, 283 (2021) 111-118, [doi:10.3233/SHTI210548](https://ebooks.iospress.nl/doi/10.3233/SHTI210548)
* C.M. Heidt, H. Hund, C. Fegeler, _A Federated Record Linkage Algorithm for Secure Medical Data Sharing_, Stud Health Technol Inform, 278 (2021) 142-149, [doi:10.3233/SHTI210062](https://ebooks.iospress.nl/doi/10.3233/SHTI210062)

## Feasibility
With the feasibility process plugin patient counts can be performed across organizations including record linkage at a central Trusted Third Party. For additional information see our papers:
* R. Wettstein, H. Hund, I. Kobylinski, C. Fegeler, O. Heinze, _Feasibility Queries in Distributed Architectures – Concept and Implementation in HiGHmed_, Stud Health Technol Inform, 278 (2021) 134-141, [doi:10.3233/SHTI210061](https://ebooks.iospress.nl/doi/10.3233/SHTI210061)
* C.M. Heidt, H. Hund, C. Fegeler, _A Federated Record Linkage Algorithm for Secure Medical Data Sharing_, Stud Health Technol Inform, 278 (2021) 142-149, [doi:10.3233/SHTI210062](https://ebooks.iospress.nl/doi/10.3233/SHTI210062)

## Feasibility MPC
Our feasibility MPC process plugin can be used to calculate patient counts across multiple organizations based on a multi party computation algorithm and without the need of a central coordinating or summarizing organization. For additional information see our paper:
* R. Wettstein, T. Kussel, H. Hund, C. Fegeler, M. Dugas, K. Hamacher, _Secure Multi-Party Computation Based Distributed Feasibility Queries – A HiGHmed Use Case_, Stud Health Technol Inform, 296 (2022) 41-49, [doi:10.3233/SHTI220802](https://ebooks.iospress.nl/doi/10.3233/SHTI220802)

## Local Service
The local services process plugin is used to test local system integration at HiGHmed organizations.

## Ping Process
The Ping process can be used to perform bidirectional communications tests between DSF instances.

### Version 0.7.0 | DSF 0.9.0
- [Process Description](Process-Ping-Description-v0.7.0)
- [Process Deployment](Process-Ping-Deployment-v0.7.0)
- [Process Configuration](Process-Ping-Configuration-v0.7.0)
- [Process Start](Process-Ping-Start-v0.7.0)

### Version 0.6.0 | DSF 0.7.0
- [Process Description](Process-Ping-Description-v0.6.0)
- [Process Deployment](Process-Ping-Deployment-v0.6.0)
- [Process Configuration](Process-Ping-Configuration-v0.6.0)
- [Process Start](Process-Ping-Start-v0.6.0)

## Update Allow List
With the update allow list process plugin HiGHmed organization can manage update the HiGHmed specific allow list.

## Update Resources
The update resources plugin is used during DSF development and allows for FHIR resource updates between DSF instances.