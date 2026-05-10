# Lab-1.3-AWS-VPC-Flow-Log-Analysis

## Overview:

This lab demonstrates how to analyze AWS VPC (virtual private cloud) flow logs to investigate attacker activity, using commands like file (determine file type) and awk (text parsing and math computations). During a cloud incident, VPC flow logs are often the first data source available. Knowing how to parse this information is valuable for a SOC analyst/incident responder during an AWS breach.  

Continuing in my investigation, I was provided with 579 gzip-compressed log files containing 173,198 flow records, with the goal to extract, filter, and examine traffic from the known attacker IP (20.106.124.93), determine a timeframe, calculate data transfer volumes, and convert pcap data into NetFlow format for comparative analysis. 


## 1: Examining the Logs

I listed the logs in the flow log directory: 579 gzip-compressed files were inside. I confirmed they were gzip compressed files with the file command. 

![Examine-Logs](Screenshots/Examine-Logs.png)

## 2: Flow Log Format

I decompressed a log with **zcat** and used **head -4**  to see the header and first few records. The log format includes: version, region, subnet-id, instance-id, interface-id, type, srcaddr, dstaddr, srcport, dstport, protocol, bytes, packets, tcp-flags, start, end, action, log-status, flow-direction, traffic-path. 

![Format](Screenshots/Format.png)

## 3: Total 

I decompressed all the logs and counted the total number of lines. Subtracting 1 for each file’s header row, I found 172,619 records to investigate. 

![Total Logs](Screenshots/Total.png)

## 4: Filtering for the Attacker’s IP

I used **zgrep** to search all log files for the IP: 20.106.124.93 and wrote the results to a new file called “attacker-flows.log”

![Filtering for attacker IP](Screenshots/Filtering.png)

## 5: Timeframe

To determine a timeframe, I sorted by start-time, found the first and last date/times, and converted to UTC. The attacker ran from Sept 28, 2023 5:22 PM to 11:59 PM UTC (around 6.5 hours)

![Timeframe](Screenshots/Timeframe.png)

## 6: Data Transfer

Using **awk**, I filtered by destination port (column 12) to port 8889 and source port 80. Port 8889 transferred 265,183,813 bytes and port 80 transferred 190,703,527 bytes. This high-volume is a potential indicator of data exfiltration over a non-standard port (8889)

![Data Transfer](Screenshots/Data-Transfer.png)

## Takeaways:

There were a few important findings in this lab. First, the 265MB of outbound traffic on a non-standard port 8889. Security groups tend to set egress rules for standard ports (SSH, HTTP etc.) The attacker specifically chose this port because they knew it wouldn’t be explicitly blocked or actively monitored. To fix this, the egress rule should be a default deny all outbound traffic, and only allow what is explicitly needed.  

Also, the uninterrupted, almost 7-hour window, the attacker had access to the system. The SOC team should have noticed this. This is more than enough time for an attacker to establish their initial foothold, persist, pivot to other systems, and access/exfiltrate whatever they can. 



























































