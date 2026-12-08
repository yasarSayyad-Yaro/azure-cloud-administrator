# Day 01 – Cloud Fundamentals

## 1. What is Cloud?

Cloud is a collection of computing services delivered through provider-managed infrastructure.

## 2. What is Cloud Computing?

Cloud computing means delivering computational resources over the internet on demand.

These resources include:

- CPU
- RAM
- Storage
- Databases
- Operating Systems
- Application Platforms
- Networking
- Security Services

### Why Do We Need Cloud Computing?

Consider a company that wants to launch an application for 100,000 employees.

To operate this application, the company needs:

- Servers
- Storage
- Networking
- Databases
- Security to protect company data
- Backup systems

Managing all this infrastructure creates significant costs, maintenance requirements, and management responsibilities.

**Cloud computing solves this problem** by allowing companies to rent computing infrastructure and services from a cloud provider instead of purchasing and maintaining everything themselves.

---

## 3. Virtualization

Virtualization is a technology that allows a single physical computer to be divided into multiple independent computing environments.

These environments are called **Virtual Machines (VMs)**.

### What is a Hypervisor?

A hypervisor is the software layer responsible for creating, running, and managing Virtual Machines.

It manages access to physical hardware resources, including:

- CPU scheduling
- Memory allocation
- Virtual hardware management

### Types of Hypervisors

#### A. Type 1 – Bare-Metal Hypervisor

- Runs directly on physical server hardware.
- Does not require a conventional host operating system underneath it.

**Examples:**
- Microsoft Hyper-V
- VMware ESXi
- Xen

#### B. Type 2 – Hosted Hypervisor

- Runs as an application on top of an existing operating system.

**Examples:**
- Oracle VirtualBox
- VMware Workstation
- VMware Fusion

---

## 4. API (Application Programming Interface)

An API is a mechanism that allows two different software applications or systems to communicate with each other.

### Important API Terminology

| Term | Explanation |
|---|---|
| API | Interface that allows software systems to communicate |
| API Endpoint | Specific address where an API can be accessed |
| Request | Message sent to an API |
| Response | Message returned by an API |
| HTTP | Protocol commonly used for API communication |
| JSON | Common data exchange format |
| Authentication | Verifying who is making a request |
| Authorization | Checking what the requester is allowed to do |
| API Key | Credential used by some APIs to identify or authorize callers |
| REST API | API architectural style commonly using HTTP |

---

## 5. Data Center

A data center is a facility that contains the infrastructure required to store, process, and transmit data.

It typically contains:

- Physical servers
- Storage systems
- Networking equipment
- Power backup systems
- Cooling systems
- Physical security infrastructure

---

## 6. Azure Regions

An Azure Region is a geographical area containing one or more Azure data centers connected through a network.

Azure has multiple regions across the world.

### Azure Regions in India

| Azure Region | Location |
|---|---|
| Central India | Pune |
| South India | Chennai |
| West India | Mumbai |
| Central South India | Hyderabad |

---

## 7. Availability Zones

An Availability Zone is a physically separate location within an Azure region.

Each availability zone has independent infrastructure, including:

- Power
- Cooling
- Networking

**Purpose:** To improve application availability by protecting workloads against failures affecting an individual data center or zone.

---

## 8. Availability Sets

An Availability Set is a logical grouping of Azure Virtual Machines designed to reduce the impact of certain hardware failures and planned maintenance events.

Availability Sets use two concepts:

### A. Fault Domain (FD)

A Fault Domain is a group of VMs that share common underlying infrastructure, such as:

- Power source
- Network switches
- Physical hardware

Azure distributes VMs across fault domains to reduce the impact of hardware failures.

### B. Update Domain (UD)

An Update Domain is a logical group of VMs that can be restarted together during planned maintenance.

Azure distributes VMs across update domains so that planned maintenance does not restart all VMs at the same time.

---

## 9. High Availability (HA) vs Disaster Recovery (DR)

| High Availability (HA) | Disaster Recovery (DR) |
|---|---|
| Minimizes service interruption | Restores service after a major disruption |
| Often uses multiple instances or zones | Often uses another region or recovery environment |
| Handles component or localized failures | Handles larger-scale failures |
| Designed for service continuity | Designed for service recovery |

---

## 10. RTO – Recovery Time Objective

RTO means the maximum acceptable time taken to restore a service after an outage.

**Example:**

A company has an RTO of 2 hours.

This means the company aims to restore the service within 2 hours after a disruptive event.

---

## 11. RPO – Recovery Point Objective

RPO means the maximum acceptable amount of data loss measured in time.

**Example:**

A company has an RPO of 15 minutes.

This means the company can tolerate losing up to 15 minutes of data.

---

## Quick Revision

| Concept | Key Point |
|---|---|
| Cloud | Collection of provider-managed computing services |
| Cloud Computing | Delivery of computing resources over the internet on demand |
| Virtualization | Dividing physical resources into independent virtual environments |
| Hypervisor | Creates and manages Virtual Machines |
| Type 1 Hypervisor | Runs directly on physical hardware |
| Type 2 Hypervisor | Runs on top of an existing OS |
| API | Enables communication between software systems |
| Data Center | Facility containing computing infrastructure |
| Azure Region | Geographical area containing Azure data centers |
| Availability Zone | Physically separate location within a region |
| Availability Set | Groups VMs to reduce hardware and maintenance-related downtime |
| Fault Domain | Protects against shared hardware failures |
| Update Domain | Helps manage planned maintenance |
| HA | Minimizes service interruption |
| DR | Restores services after major disruptions |
| RTO | Maximum acceptable service restoration time |
| RPO | Maximum acceptable data loss measured in time |

---
