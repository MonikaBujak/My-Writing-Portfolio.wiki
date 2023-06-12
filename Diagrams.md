# Network Slicing in 5G

Definition of Network Slicing:

Network slicing is a network architecture in 5G technology that enables the creation of multiple, virtualized, independent networks on a shared infrastructure, as shown in Figure 1: Network Slicing Architecture. The basic idea behind network slicing is to “slice” the existing infrastructure into multiple, virtual, end-to-end networks, which are highly programmable and scalable. 

Thus, the network slice is a separate, self-contained, and independently secured part of the underlying network infrastructure. Each network slice is designed to fulfill the specific requirements of the tenant or a group of tenants, such as autonomous vehicle, smart factory or an application. Each network slice is highly programmable, scalable and has its own dedicated resources.

**Figure 1: Network Slicing Architecture**
![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/9cff5e3b-9dd3-48ff-8110-2371ab492f82)


# Features of Network Slice

Since each network slice is a virtualized part of the physical network, it is:
* highly scalable and flexible – can be configured instantly, on demand
* isolated from other network slices – the breakdown or overload of one slice does not affect the functioning of the others
* independently secured – each slice has its own security
* end-to-end – from Data Centre to User Equipment through separate access, transport and core slices
* automatized – the lifecycle of a network slice is automatically managed, which reduces the costs.

**Figure 2: Features of Network Slice**

![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/4d171364-21ee-4502-9fdc-69b8ecee2eb7)

Therefore, operators are provided with the exclusive capability to satisfy customer’s individual requirements and deliver them customized services in a cost-effective way.

# 5G Network Core

One of the most fundamental characteristics of 5G core architecture is Control and User Plane Separation (CUPS) and Service Based Interface (SBI).

More specifically, as shown in Figure 3: 5G Core Architecture, User Plane Function, (UPF) is separated from other network functions in 5G core and located closer to UE. 

The significance of UPF's location and proximity to UE lies in its responsibility for initiating a protocol data unit (PDU) session for incoming QoS flows. The closer UPF is to the UE, the faster its reaction time will be for incoming QoS flows, resulting in lower latency. 

The remaining network functions provide rules and policies for PDU session, while freely communicating with each other. 

**Figure 3: 5G Core Architecture**

![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/c3c6e583-b3b1-409c-b9da-0aa01f932702)

# Business Benefits of 5G Network Slicing

Benefits for Businesses:

Businesses are offered network slicing as a platform, which provides a variety of benefits. The Figure 4: Business Benefits of 5G Network Slicing below presents the most significant benefits of network slicing for businesses. Furthermore, network slicing offers the same services as a private, dedicated network, however, in a more cost-efficient manner.

**Figure 4: Business Benefits of 5G Network Slicing**
![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/8993f805-41e3-45f0-b92d-d480b6e95331)

# Drivers of 5G Network Slicing

Network slicing is believed to be the most prominent technological advancement in 5G mobile network. The design and development of network slicing has been triggered in the face of the rapidly growing digitalization of the world, that is:
* the increasing number of smart devices
* the growth of multimedia services demanding higher data rates
* the emergence of applications with specific requirements concerning throughput, latency and reliability
* the emerging 5G era new use cases, such as autonomous vehicles, 4.0 industry, augmented reality

**Figure 5: Drivers of 5G Network Slicing**
![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/e81d4470-859e-43ff-bcc8-ee6932e8a2fe)

# Use Cases of Network Slicing

## Smart Factory

Network Slices in Smart Factory:

As the complexity of the factory network increases, assigning each part of the network to a single, customized slice seems to be the best solution to ensure efficiency and seamless performance of the factory. Each part of the industrial site can be served by the specific, independent slice, which is designed to satisfy the demands of a specific part of the factory network. 

For instance, one slice can provide high bandwidth and data collection of CCTV, another one can ensure seamless connectivity between multiple sensors, as shown in Figure 6: Smart Factory Network Slices. 

**Figure 6: Smart Factory Network Slices**
![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/693033d1-1d4d-41f0-be7d-133347f06161)

## Smart City

Network Slices in Smart City:

Network slicing offers a solution by dividing a network into programmable slices that ensure optimal performance for various applications, as shown in Figure 7: Smart City Network Slices.

More importantly, the slices can be managed, customized and secured independently, and not affect one anotherif one slice is overloaded or down. 

For example, in the event of a disaster, Smart City residents can utilize their mobile phones to upload videos, photos, send messages, and make video calls. Despite the significant increase in data flow, emergency calls are not impacted. The emergency calls are part of a separate network slice that has its own network connection, ensured traffic load, priority, and security. Mobile operators can ensure a connection for emergency calls, even if the public network is overloaded.

**Figure 7: Smart City Network Slices**
![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/44a9c3ba-e06b-437d-8fc6-d8099fad996b)

## Autonomous Vehicle

Network Slices in Autonomous Vehicle:

One single, physical network is incapable of fulfilling all the requirements of autonomous vehicle. Instead, we need multiple, virtualized network slices, where, for instance, on slice can be for ultra-reliable, low-latency communication and separate one to support bandwidth-hungry applications, as shown in Figure 8: Autonomous Vehicle Network Slices. 
Thus, network slicing is the most fundamental enabler of autonomous vehicles.

**Figure 8: Autonomous Vehicle Network Slices**
![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/8375226b-d8ab-48c3-b9ed-e6c99ded2269)

# Recursive Model of 5G Network Slicing

The architecture of 5G network is based on the recursive model, presented in Figure 9: 5G Recursive Model. It allows each part of the network service to be instantiated and deployed repeatedly at different places, at the same time. 

In this way one service can be created out of the instances of already existing services or their parts. In the virtualized infrastructure, the recursive model allows the creation of the customized and independent instances of the network, i.e. “slices”, with dedicated resources and their own security. 

**Figure 9: 5G Recursive Model**

![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/ca9f98e1-43d3-40de-86ef-de3561e0da8e)

# Cloud Enabled Small Cell in 5G

Data Plane Virtualization in Cloud Enabled Small Cell:

The data plane refers to the computing, storage and networking resources at the radio access node, edge cloud and data centre. 

The virtualization of those resources, their management and orchestration is performed using software-defined networking (SDN) approach. The example of this approach in cloud enabled small cell (CESC) is presented in Figure 10: Cloud Enabled Small Cell.

**Figure 10: Cloud Enabled Small Cell**

![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/eaf67edf-e76f-4e4d-9364-8e97caecd33c)

1. The CESC Manager initiates SDN operations. 
2. The resources from Main Data Centre are virtualised and instantiated into separate Light DC and allocated at the Small Cell to form the CESC. 
3. The Virtualized Infrastructure Manager (VIM) controls all clusters of CESC. It is responsible for analysing, monitoring and optimizing the resources from all distributed CESCs.
4. The resources from CESCs are used to design a network service in the SLA-complaint manner and offered to a tenant.

The CESC Manager not only supervises and orchestrates the infrastructure of CESC, but also acts as a middleware between the infrastructure and tenants. 

More specifically CESC Manager:
* controls and orchestrates Light DC and small cell functions in the cloud environment
* organizes the allocation of radio resources
* coordinates the delivery of the services according to SLA
* ensures the service fulfils SLA requirements

# Cooperation of Network Operator and Service Provider in 5G Network Slicing

Digital service providers can browse and select form the wide range of network services provided by different network operators. As shown in Figure 11: Cooperation of Network Operators and Service Providers, digital service provider combines network resources and functions from network operator A and B to create a comprehensive digital service based on customer’s SLA. 

The management and orchestration of this service is performed by the service provider.

**Figure 11: Cooperation of Network Operators and Service Providers**
![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/661e80ff-d69b-493f-bf52-4a662504b62c)


# Cooperation of Service Providers in 5G Network Slicing

Even if customer’s requirements extend over the capabilities of one digital service provider, it is possible for multiple digital service providers to cooperate in fulfilling customer’s needs. 

For instance, such cooperation is envisioned in roaming scenario as well as in case of specific business vertical’s request, as shown in Figure 12: Cooperation of Service Providers. In both cases, the need of extending network capabilities from one provider to the other has to be specified in SLA. 

**Figure 12: Cooperation of Service Providers**
![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/dce35ed6-f81d-4d58-84ea-c0eb9f8e0fd5)

# The Architecture of 5G RAN with the Controller Layer

The disaggregation of CU from DU allows certain CU functionalities to be virtualized. The virtualization of RAN control functionalities in CU, as applications (APPs), is provided by the Controller Layer, as it is shown in Figure 13: The Architecture of 5G RAN with the Controller Layer. 

**Figure 13: The Architecture of 5G RAN with the Controller Layer**

![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/94601f49-4294-4b6a-b23b-447088fe5cbf)

The APPs can run on northbound interface (NBI) over corresponding cross-slice (XSC) and intra-slice controller (ISC). 

The Controller Layer is connected with gNB via the southbound interface (SoBI) and communicates with it through the RAN Controller Agent (RCA), which is situated in gNB and acts as a middleware. 

In fact, each virtualized NF in CU or DU is connected to the Controller Layer via RCA. The capabilities of RCA involve the following: 
* collects most recent information from NFs,
* exposes the data from NFs to the Controller Layer,
* assembles the analytics from UEs and RAN, regarding channel quality, power level, radio resource usage etc., and forwards it to the Controller Layer,
* interfaces the re-configuration information from the Controller Layer to NFs in CU and DU. 

# Network Slicing in RAN

The slice awareness and slice selection is provided in radio access network (RAN) by the 3GPP specification: Release 15 for Next Generation-RAN. In line with this, slicing in RAN is envisioned as extremely flexible and adjustable. It foresees a number of scenarios to satisfy the requirements of tenants, such as: latency, data rate or number of connections. In some of these scenarios, the resources in RAN can be shared among different network slices provided that all the quality of service (QoS) requirements are maintained. 

As shown in Figure 14: Network slicing in RAN, one PDU session can be initiated for one slice instance, namely the enhanced mobile broadband (eMBB) and low-latency enhanced mobile broadband (LL-eMBB). 

One PDU session can comprise of one or a number of QoS flows. The incoming QoS flows, on the basis of their QoS profiles, are mapped to specific data radio bearers (DRBs) with assigned profiles and airtime. It also provides mobility management and data encryption.

**Figure 14: Network Slicing in RAN**

![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/633803cd-14cb-4684-9b91-7a9a9e0974cd)

# Functional Split in 5G RAN

The baseline architecture of 5G RAN is comprised of the functional split, as shown in Figure: Functional Split, the baseband unit (BBU) is split into distributed unit (DU) and centralized unit (CU). 
The significance of this architecture relies on the fact that multiple DUs can be connected to one CU located at next generation Node B (gNB), as shown in Figure 15: Functional Split. 

**Figure 15: Functional Split**

![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/e953c6ae-95a0-48e2-86a1-aa1ed70f06f5)

# Transport Network Architecture

The transport network domain in 5G system must implement such technological solutions which provide high level of flexibility, allocate the radio resources efficiently, balance and optimize the traffic load. 

The proposed solution involves functional split in RAN, which means dividing the baseband unit (BBU) into a distributed unit (DU) and a centralized unit (CU). This technological solution is the response to the densification of the traffic and need for the greater flexibility to serve diverse users. 

The transport network becomes more modular and scalable. The single backhaul is divided into fronthaul, midhaul and backhaul, as shown in Figure 16: Transport Network Architecture, which enables greater flexibility and diversification.

**Figure 16: Transport Network Architecture**
![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/79b69372-f47f-4d58-b522-e5ce2d721303)

# Load Balancer in 5G Transport Network

Since transport network management is primarily based on IP routing, transport layer slicing mainly involves traffic routing and prioritization. This is accomplished by the load balancer such as software-defined networking (SDN). The difference between transport system with and without load balancer is shown in Figure 17: Load Balancer. 

**Figure 17: Load Balancer**

![image](https://github.com/MonikaBujak/My-Writing-Portfolio/assets/127039532/0c4584e1-38c8-42cb-a920-1057e32dc7b2)

Software-defined networking (SDN) not only intelligently steers, maintains and balances the traffic, but it is also responsible for:
* creating and managing the transport slices
* optimizing transport slices
* orchestrating services and allocating resources on transport slices

Higher level of modularity of transport network along with the intelligent traffic steering system enable efficient transport slice creation and management.








