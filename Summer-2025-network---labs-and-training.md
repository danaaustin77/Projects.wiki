Executive Summary
Over a six-week period from July to August 2025, a team of six undergraduate and two graduate students successfully designed, built, and deployed a sophisticated, multi-layered network and server infrastructure. This project transformed theoretical CompTIA Network+ concepts into practical, hands-on experience by creating a permanent, segregated lab environment for cybersecurity education. Students were organized into specialized teams, Core Networking, Server Infrastructure, and Red Team Operations, to tackle distinct project phases. They moved beyond classroom learning to perform physical cable termination, rack and configure enterprise-grade equipment, implement a complex IP segmentation strategy, and deploy a suite of virtualized servers and security tools, including Splunk and FreeIPA.
________________________________________
Introduction & Project Objectives
The primary goal of this summer initiative was to create a functional and secure training ground for future cybersecurity activities. The project was designed to provide students with immersive, real-world experience that mirrors the challenges and tasks faced by network administrators and cybersecurity professionals. The key objective was to build a network from the ground up, segmenting it to support both standard student work and specialized offensive security (Red Team) exercises simultaneously and securely.
________________________________________
Phase 1: Physical Network Infrastructure Build-out 🛠️
The project began at the most fundamental layer of networking: the physical infrastructure. This foundational phase ensured students understood that robust digital networks are built on solid physical components.
•	Hardware Deployment: Students were responsible for the physical installation of various enterprise-grade Cisco and Extreme networking switches and routers. They also racked and cabled the Dell server hardware that would later host the virtualized environment. This provided direct experience with data center hardware management.
•	Custom Cabling: Rather than relying on pre-made cables, students developed a critical hands-on skill by creating their own Cat6 ethernet cables. This involved measuring, cutting, stripping, and properly terminating the cables with RJ45 connectors according to TIA/EIA-568 standards. This task reinforced their understanding of the OSI model's Layer 1 and the importance of physical connectivity in network troubleshooting.
•	Wireless Configuration: A wireless access point was integrated into the network, secured using the WPA3 protocol. Given the lab's location within a room that functions as a Faraday cage, the team made a practical security decision not to hide the SSID, understanding that the physical RF isolation provided sufficient boundary control.
________________________________________
Phase 2: Logical Network Design & Segmentation 
With the physical layer in place, the teams transitioned to designing the logical network topology. This phase was critical for implementing the security-focused goal of network segmentation. The students designed a multi-tiered IP addressing scheme to create distinct broadcast domains for different operational purposes.
•	IP Addressing Strategy: The network was architected using three different private IP address classes to ensure clear separation:
o	Core Network: Utilized the $10.0.0.0/8$ address space for backbone infrastructure.
o	Student Work Area: Assigned the $172.16.0.0/12$ address space for general-purpose student workstations and projects.
o	Red Team Room: Isolated within the $192.168.0.0/16$ address space, creating a contained "sandbox" for offensive security tools and exercises.
•	Implementing Security Boundaries: The critical separation between the Red Team and Student Work areas was enforced at the router level. Students configured Access Control Lists (ACLs) on the router separating these two subnets. This was a direct, practical application of network security policy, preventing unauthorized traffic flow between the offensive security environment and the general work area.
________________________________________
Phase 3: Virtualization & Server Infrastructure Deployment
This phase moved the project into modern system administration, leveraging hypervisors to build a dynamic and scalable server environment on top of the physical network.
•	Hypervisor Environment: Using the deployed Dell hardware, students installed and configured two powerful hypervisors: Proxmox and Unraid. This gave them experience with different virtualization platforms and philosophies, a valuable skill in today's diverse IT landscape.
•	Virtual Networking: Within the hypervisors, students constructed a complex virtual network fabric. They created virtual switches (vSwitches) to manage traffic between virtual machines and configured virtual LANs (VLANs) to extend their network segmentation policy into the virtual environment. They also deployed virtual Cisco routers (vRouters) to practice router configuration in a simulated, low-risk setting.
The final stage of the build-out involved deploying virtual machines (VMs) and the services necessary to support a fully functional IT environment and cybersecurity training platform.
•	Operating System Deployment: The teams deployed a variety of VMs to serve different roles, reflecting the heterogeneity of real-world networks. This included:
o	Windows Server and Ubuntu Server for backend services.
o	Linux Mint and Ubuntu Desktop VMs to act as student workstations.
o	Kali Linux, deployed as a dual-boot option on workstations, providing the essential toolkit for the Red Team.
•	Core Service Configuration: Students went beyond basic OS installation to configure critical network services:
o	Apache Web Server: Deployed on an Ubuntu Server to host web applications.
o	FreeIPA: Implemented as an alternative to Microsoft Active Directory, providing centralized identity management (Authentication, Authorization, and Accounting) for the Linux environment.
o	Splunk and Wazuh: were deployed to function as a Security Information and Event Management (SIEM) and Security Orchestration, Automation, and Response (SOAR) platform. This gave students invaluable experience with enterprise-grade security monitoring and log analysis.
________________________________________
Connecting Theory to Practice: The Value of Hands-On Experience
This project's true value lies in how it bridged the gap between theoretical knowledge and professional competency. While the CompTIA Network+ curriculum provided the "what" and "why," this lab provided the essential "how."
The experience was defined by real-world problem-solving. When faced with inevitable technical hurdles, the students were guided to develop a systematic troubleshooting methodology. Rather than being given answers, they were taught to deconstruct complex problems, isolate variables, and test solutions sequentially from one end of the network to the other. This process builds resilience and analytical mindset that is indispensable in any technological role.
Furthermore, the students embraced modern tools by leveraging AI assistants to research best practices and assist in troubleshooting. This demonstrates an ability to adapt and utilize cutting-edge resources to solve problems efficiently.
By building this lab, these students didn't just study for a test; they practiced being professionals. They configured ACLs that enforce actual security policy, deployed a SIEM that ingests real network logs, and troubleshooted connectivity issues that had tangible consequences. This immersive, hands-on experience is invaluable, equipping them with practical skills, confidence, and proven abilities that will distinguish them as they launch their careers in cybersecurity.

