# Task 4: Setup and Use a Firewall on Windows

## Objective
Configure and test basic firewall rules to allow or block network traffic.

## Tool
Windows Defender Firewall (PowerShell, run as Administrator)

## Steps

### 1. Find the IP address
```
ipconfig
```
See `screenshots/task_4.png`.

### 2. Check the firewall status
```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled
```

### 3. Block inbound Telnet (port 23)
```powershell
New-NetFirewallRule -DisplayName "Block Telnet 23" -Direction Inbound -Protocol TCP -LocalPort 23 -Action Block
```

### 4. Verify the rule
```powershell
Get-NetFirewallRule -DisplayName "Block Telnet 23"
```

### 5. Remove the test rule
```powershell
Remove-NetFirewallRule -DisplayName "Block Telnet 23"
```

## How a firewall filters traffic
A firewall checks network traffic against rules based on direction, port, protocol, program and IP address. It then allows or blocks the traffic.

Port 23 is used by Telnet, which sends data, including passwords, without encryption. SSH (port 22) is the safer choice.
