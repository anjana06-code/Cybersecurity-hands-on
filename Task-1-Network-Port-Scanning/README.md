\# Task 1: Network Port Scanning Using Nmap



\## Objective

To identify open ports on a computer using Nmap and understand the security risks associated with exposed services.



\## Tools Used

\- Nmap 7.993

\- Command Prompt

\## Scan Details

\- Target: `127.0.0.1` (localhost)

\- Scan Type: TCP SYN Scan

\- Operating System: Windows 11



\*\*Note:\*\* Only my own computer was scanned. The college hostel network was not scanned.



\## Commands Used



\### 1. Check Nmap Installation

```cmd

nmap --version

```



\### 2. Scan Localhost

```cmd

nmap -sS 127.0.0.1

```



\### 3. Save Scan Results

```cmd

nmap -sS -oN scan-results.txt 127.0.0.1

```



\### 4. Identify Processes Using Open Ports

```powershell

Get-NetTCPConnection -State Listen

```



\### 5. Verify Windows Services

```cmd

tasklist /svc /fi "PID eq 7248"

tasklist /svc /fi "PID eq 1576"

```



\## Scan Results



The scan detected 10 open TCP ports and 990 closed TCP ports.



| Port | Service | Identified Process |

|---|---|---|

| 135 | MSRPC | svchost |

| 445 | Microsoft-DS | System |

| 902 | VMware-related | vmware-authd |

| 912 | VMware-related | vmware-authd |

| 2179 | VM-related | vmms |

| 3306 | MySQL | mysqld |

| 3389 | Remote Desktop | svchost |

| 5432 | PostgreSQL | postgres |

| 8080 | HTTP Proxy (Nmap label) | java |

| 16992 | AMT SOAP HTTP (Nmap label) | LMS |



\*Note: Nmap service names are identification guesses based on port numbers. The exact application behind the LMS process was not verified.\*



\## Security Observations

\- Open ports may expose services to unwanted connections.

\- Unnecessary services should be disabled when appropriate.

\- Remote Desktop, SMB, MySQL and PostgreSQL should be properly secured.

\- Firewalls should allow only necessary connections.



No services were disabled or modified during this task.



\## Conclusion

Successfully performed a TCP SYN scan on my own computer using Nmap, identified open ports, saved the scan results and checked the processes associated with the detected ports.

