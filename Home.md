#### Purpose
The goal of this project is to provide a quick method to build a full Splunk cluster following Splunk PS best practices.
For now this project build supports a single site indexer and SH cluster.  

This is intended to be used in conjunction with https://github.com/vomesh/splunk_cluster  (currently private)

#### Requirements & Performance
- This builds 10 VMs with 2-4 CPU and 2-4GB RAM.  I have tested on MAC with 16GB RAM and Windows with 64GB RAM.
- The build time for the first _vagrant up_ was about 24 minutes on SSD storage. (19 minutes if CentOS image is already downloaded)
- Assumes internet access to download OS and supporting packages

