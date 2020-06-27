# Some tips for running ALFA inside the Amazon EC2

## Edge Node

Amazon EC2 provides two IPs.

The external IP should be used during the installation phase.

The internal IP should be used to configure the Edge Node inside the Web Client

O docker swarm toker generated is using the INTERNAL IP, YOU MUST TO CHANGE IT TO THE REMOTE IP TO JOIN A NODE IN ANOTHER CLOUD OR EVEN IN THE EDGE