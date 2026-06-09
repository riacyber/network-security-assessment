# Network Security Assessment Report
Prepared by: Maria Goodell
Date: May 2026

## 1. Introduction
This report presents the findings of a network scan conducted on scanme.nmap.org using Nmap.

## 2. Ethical Notice

The target used in this assessment (`scanme.nmap.org`) is a publicly available host provided specifically for testing and learning purposes. The scan was conducted in accordance with its intended educational use.


## 3. Tools Used
- Nmap

## 4. Methodology
The following command was used:
nmap -sV -A scanme.nmap.org

## Scan Screenshot

![Nmap Scan Screenshot](screenshots/scan.png)


## 5. Findings

### Port 22 (SSH)
- Status: Open
- Service: OpenSSH 6.6.1p1 (Ubuntu)

**Analysis:**
The SSH service allows remote login access to the system. The detected version (OpenSSH 6.6.1) is relatively old and may contain known vulnerabilities if not properly patched.

**Risk:**
Attackers may attempt brute-force attacks or exploit known vulnerabilities in outdated SSH versions to gain unauthorized access.

**Recommendation:**
- Disable password authentication and use SSH key-based authentication
- Restrict access using firewall rules (e.g., allow only specific IPs)
- Ensure the SSH service is regularly updated

### Port 80 (HTTP)
- Status: Open
- Service: Apache httpd 2.4.7 (Ubuntu)

**Analysis:**
The system is running an Apache web server, which serves web content. The version detected is older and could potentially expose known vulnerabilities.

**Risk:**
An outdated web server may be vulnerable to attacks such as directory traversal, misconfigurations, or exploitation of known Apache vulnerabilities.

**Recommendation:**
- Upgrade Apache to the latest stable version
- Disable unnecessary modules
- Consider enforcing HTTPS instead of HTTP

### Port 9929 (Nping Echo)
- Status: Open
- Service: Nping Echo

**Analysis:**
This service is used for network testing and packet generation. It is not typically required in production environments.

**Risk:**
If left exposed, it could potentially be used for network probing or misuse by attackers.

**Recommendation:**
- Disable the service if not required
- Restrict access via firewall rules

### Port 31337 (tcpwrapped)
- Status: Open
- Service: tcpwrapped

**Analysis:**
The tcpwrapped state indicates that access to this port is controlled by TCP wrappers or firewall rules, limiting visibility into the actual service.

**Risk:**
While access is restricted, the presence of a hidden service may still present a risk if misconfigured.

**Recommendation:**
- Verify the necessity of this service
- Ensure proper firewall configuration and access control policies

## 6. Risk Assessment

The system exposes multiple open ports, including SSH and HTTP services running older versions. These services may present potential entry points for attackers if not properly secured.

Overall Risk Level: **Medium**

Key concerns include:
- Outdated software versions
- Open remote access services (SSH)
- Publicly accessible web server

## 7. Conclusion

The scan revealed several open ports and services that could pose security risks if left unmonitored. While the system appears functional, improvements in service hardening, updates, and access control are recommended to enhance overall security posture.