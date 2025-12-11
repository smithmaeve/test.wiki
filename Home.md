## What Is Owl Integrations?

OWL Integrations aims to bring reliable connectivity to all environments, especially ones that remain out of reach of current systems [1]. They achieve this using their Internet-of-Things (IoT) devices known as DuckLinks. These devices are designed to communicate over the long-range protocol LoRa and form mesh networks. Any data collected by the DuckLinks is aggregated on their cloud software, the Duck Management System, which allows for remote visualization and device monitoring. The products have been utilized in a variety of industries including agriculture, asset tracking, space, and defense [1].

### History of Owl Integrations

Owl Integrations evolved from IBM’s Call for Code in 2018 [1]. Due to the number of major Atlantic hurricanes the previous year, IBM prompted developers to create solutions that would improve the disaster response process. OWL proposed a system that would restore a level of connectivity to these affected areas, allowing for emergency communication. OWL was awarded the Global Grand Prize and launched their company. They have continued to expand both their technology and their applications [1].

## What is Formula SAE?

The senior design project sponsored by OWL Integrations provided an open-ended prompt that allowed the team to identify a real-world scenario that could benefit from their technologies. This gave the team the opportunity to work through the entire engineering design process, from initial brainstorming to evaluating which challenges were feasible. A collaboration with the Formula SAE team quickly developed and was enthusiastically supported by all parties involved.

Formula SAE is a university-level engineering competition in which students design, build, and compete formula-style vehicles [2]. The University of Connecticut's Formula SAE team is a well-established organization that constructs a new Internal Combustion (IC) vehicle and a new Electric Vehicle (EV) each year. While each car is equipped with a wide range of sensors, the team does not currently have the capability to transmit live data from the vehicle to team members on the side of the track. 

### How does OWL Integrations Help?

During competition runs, UConn's Formula SAE team must currently wait until after the car is plugged in before retrieving any of the sensor data collected. Only then can their analysis begin. The team is limited in their ability to make quick, data-drive decisions during the actual competition. Integration DuckLinks into the vehicle provides a solution. DuckLinks enable low-power data transmission using LoRa [1]. The team gains the opportunity to make decisions based on the live transmission of data. They can make real time adjustments and alter their driving strategies immediately. 

## Project Architecture
<img width="481" height="501" alt="arch drawio" src="https://github.com/user-attachments/assets/dabf42d8-17fd-40fe-a091-7d4e894510b3" />

This diagram represents the overall architecture of the project. The system currently transmits data collected by the car sensors over the Controller Area Network (CAN). The DuckLinks will receive these CAN data packets, extract the relevant information, and forward it over LoRa to the gateway station. From here, the data is transmitted to the cloud platform, the Duck Management System, which makes the information available via a WebSocket for a real-time display of information on the dashboard. 

The project team consists of four computer science students and three computer engineering students. The computer engineering team will focus on the first portion of the architecture, with the primary goal of integrating the DuckLinks with the existing car mechanisms. The computer science team is responsible for two main deliverables: a machine learning component and a live dashboard. In their project description, the sponsor emphasized an interest in incorporating machine learning and edge computation into the project. To fulfill this requirement, a battery anomaly detection machine learning model will run either directly on the DuckLink or on a Google Coral Board also located on the car. 

## What Problem Does Machine Learning Solve?

Lithium-ion batteries are widely utilized in Electric Vehicles due to their power advantages, but they can be prone to performance degradation or other accidents like combustion. EV battery packs consist of numerous battery cells, hence the development of effective early anomaly detection is crucial for the safe operation of these vehicles. 

Much research has been conducted on fault diagnosis of battery systems. The methods presented can be divided into four categories: threshold-based, model-based, knowledge-based, and data-driven methods [3]. 

## References
1. Owl Integrations. “About.” https://www.owlintegrations.com/about
2. SAE International. "About Formula SAE Series." https://www.sae.org/events/student/about/formula
3. C. Sun, Z. He, H. Lin, L. Cai, H. Cai & M. Gao, “Anomaly detection of power battery pack using gated recurrent units based variational autoencoder,” *Applied Soft Computing*, vol. 132, p. 109903, 2023. doi:10.1016/j.asoc.2022.109903. [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S1568494622009528)


