## List 2 differences between firewalls and an IDS?

Firewalls act as a barrier between internal and external networks, selectively allowing or blocking traffic based on pre-defined rules, whereas IDS monitors network traffic, detects and alerts on any suspicious activity or security threats.

Firewalls can only block specific types of network traffic based on their source, destination, and protocol, while IDS can detect a wide range of attacks, including unknown and emerging threats, by analyzing network packets in real-time.

## Under what circumstances would you choose a network-based IDS over a host-based IDS?
### A network-based IDS (NIDS) would be preferable over a host-based IDS (HIDS) in the following circumstances:

When the organization has a large number of networked devices and requires centralized monitoring and management of network traffic.

When there is a need to monitor traffic between different network segments or between geographically dispersed locations.

When the organization needs to detect attacks that cannot be identified by HIDS, such as network-based attacks or attacks that exploit vulnerabilities in network protocols.
## Name 3 major drawbacks of a NIDS?
### The major drawbacks of a network-based IDS are:

False positives: NIDS can generate a large number of false positives, as they rely on signatures and patterns to identify attacks, which can be triggered by legitimate traffic or by slight variations in attack techniques.

Performance impact: NIDS can have a significant impact on network performance, as they require processing power and memory to analyze and store network packets.

Blind spots: NIDS can have blind spots, where they cannot detect attacks due to encrypted traffic, network topology, or misconfiguration of the system.