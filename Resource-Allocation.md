# Total Resources Available on Server:
VCPUs: 16

RAM: 64GB

Disk Space: 1TB

# Goals:
1. Maintain enough resources on server so that it can perform host tasks
2. Provide as many resources to virtual machines as possible

# Proposal:
* Reserve 25% of total resources for Server:
     - VCPUS: 4
     - RAM: 16 GB
     - Disk Space: 250 GB
* Remaining Resources:
     - VCPUS: 12
     - RAM: 48GB
     - Disk Space: 750 GB

# How do we distribute the resources to accommodate everyone's needs?
* Jiangnan:
     - N/A
* Leiquan:
    - 4 GB RAM, 2 VCPUS, 10 GB
* Ben:
     - Compute Enigne. Used for real-time traffic control. 
          + IP Address: 192.168.0.120
          + Ideal resource requirements: 8 VCPUs, 32 GB RAM, 300 GB Disk Space
          + Minimum resource requirements: 2 VCPUs, 8 GB RAM, 100 GB Disk Space
     - NSQ Publisher. Used to publish traffic data to Spark Engine
          + IP Address. 192.168.0.121
          + Ideal resource requirements: 4 VCPUs, 16 GB RAM, 50 GB Disk Space
          + Minimum resource requirements: 1 VCPU, 2 GB RAM, 25 GB Disk Space
* Anybody else on the server?