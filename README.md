# Network Port Scanning Using Nmap

**Cyber Security Internship – Task 1**

## 1. Objective

To identify open ports on a computer using Nmap, find the services running on those ports, and understand their possible security risks.

## 2. Tools Used

- Nmap 7.993
- Command Prompt

## 3. Scan Details

| Detail | Value |
|---|---|
| Target IP | `127.0.0.1` |
| Target | Localhost (My Computer) |
| Scan Type | TCP SYN Scan |
| Operating System | Windows 11 |

**Note:** The scan was performed only on my own computer. The college hostel network was not scanned.

## 4. Steps Performed

### Step 1: Check Nmap Installation

```cmd
nmap --version
```

Nmap was successfully installed and verified.

### Step 2: Scan for Open Ports

```cmd
nmap -sS 127.0.0.1
```

This command performs a TCP SYN scan on the local computer.

### Step 3: Identify Running Processes

```powershell
Get-NetTCPConnection -State Listen |
Where-Object { $_.LocalPort -in 135,445,902,912,2179,3306,3389,5432,8080,16992 } |
ForEach-Object {
    $p = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    [PSCustomObject]@{
        Address = $_.LocalAddress
        Port = $_.LocalPort
        PID = $_.OwningProcess
        Process = $p.ProcessName
    }
} | Format-Table -AutoSize
```

This command identifies the processes listening on the discovered ports.

### Step 4: Check Windows Services

```cmd
tasklist /svc /fi "PID eq 7248"
```

```cmd
tasklist /svc /fi "PID eq 1576"
```

These commands identify the Windows services associated with the selected process IDs.

## 5. Scan Results

- Host Status: Up
- Open TCP Ports: 10
- Closed TCP Ports: 990

### Open Ports Found

| Port | Service | Process |
|---|---|---|
| 135 | msrpc | svchost |
| 445 | microsoft-ds | System |
| 902 | iss-realsecure | vmware-authd |
| 912 | apex-mesh | vmware-authd |
| 2179 | vmrdp | vmms |
| 3306 | mysql | mysqld |
| 3389 | ms-wbt-server | svchost |
| 5432 | postgresql | postgres |
| 8080 | http-proxy | java |
| 16992 | amt-soap-http | LMS |

## 6. Security Observations

Open ports may create security risks if their services are not properly protected.

- Port 445: Restrict file-sharing access.
- Port 3306: Protect MySQL database access.
- Port 3389: Secure Remote Desktop connections.
- Port 5432: Restrict PostgreSQL access.
- Port 8080: Check and secure the running Java application.
- Other services should also be restricted to authorised access where necessary.

No services were disabled or modified during this task.

## 8. Conclusion

Successfully installed Nmap and performed a TCP SYN scan on my computer. Identified 10 open TCP ports, checked their associated processes, and studied possible security risks.

This task provided practical knowledge of basic network scanning, port identification, and service security.

**Scan Target:** `127.0.0.1` (Localhost)
