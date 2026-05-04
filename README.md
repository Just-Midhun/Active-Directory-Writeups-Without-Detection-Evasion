# Active Directory Penetration Testing Guide (Completely Based of PJPT)

A comprehensive guide to Active Directory enumeration, exploitation, and post-compromise techniques based on hands-on lab experience.

## 📚 Table of Contents

### Core Attack Phases
1. [Initial Attack Vectors](01-initial-attack-vectors.md)
   - LLMNR Poisoning
   - SMB Relay Attacks
   - MITM6 (IPv6 DNS Poisoning)

2. [Post-Compromise Enumeration](02-post-compromise-enumeration.md)
   - LdapDomainDump
   - BloodHound
   - PlumHound
   - PingCastle

3. [Post-Compromise Attacks](03-post-compromise-attacks.md)
   - Pass-the-Hash
   - Dumping Credentials
   - Kerberoasting
   - Token Impersonation
   - LNK File Attacks
   - GPP/cPassword Attacks

4. [Post-Domain Compromise](04-post-domain-compromise.md)
   - NTDS.dit Dumping
   - Golden Ticket Attacks

5. [High-Risk Exploits](05-high-risk-exploits.md)
   - ZeroLogon (CVE-2020-1472)
   - PrintNightmare (CVE-2021-1675)

6. [Post-Exploitation](06-post-exploitation.md)
   - File Transfers
   - Persistence
   - Pivoting

### Practical Walkthroughs
- [Lab Setup Guide](lab-setup.md)
- [TryHackMe - VulnNet AD Walkthrough](thm-vulnnet-ad.md)
- [Tools & OPSEC](tools-and-opsec.md)

## 🎯 Lab Environment

### Network Topology
```
Domain: MARVEL.local
├── HYDRA-DC    (IP-DC)      - Domain Controller
├── PUNISHER    (IP-PNSH)    - Workstation (fcastle)
├── SPIDERMAN   (IP-SPDR)    - Workstation (peterparker)
└── KALI        (IP-ATK)     - Attacker Machine
```

### User Accounts
| Username | Password | Role | Machine |
|----------|----------|------|---------|
| Administrator | P@$$w0rd | Domain Admin | DC |
| fcastle | Password1 | Local Admin | PUNISHER |
| peterparker | Password1 | Local Admin | SPIDERMAN |
| tstark | Password | Domain User | - |
| SQLService | MYpassw@rd | Service Account | DC |

## 🛠️ Tools Used

### Reconnaissance & Enumeration
- `nmap` - Network scanning
- `crackmapexec` - SMB enumeration
- `ldapdomaindump` - LDAP enumeration
- `BloodHound` - AD relationship mapping
- `PlumHound` - BloodHound reporting

### Credential Attacks
- `Responder` - LLMNR/NBT-NS poisoning
- `ntlmrelayx` - SMB relay attacks
- `mitm6` - IPv6 DNS poisoning
- `hashcat` - Hash cracking
- `GetUserSPNs.py` - Kerberoasting

### Exploitation
- `psexec.py` - Remote shell access
- `wmiexec.py` - WMI-based execution
- `secretsdump.py` - Credential dumping
- `mimikatz` - Windows credential extraction
- Metasploit Framework

### Post-Exploitation
- `incognito` - Token impersonation
- Meterpreter sessions
- Custom PowerShell scripts

## ⚠️ OPSEC Considerations

Different tools have varying levels of operational security:

| Tool/Action | OPSEC Level | Why |
|-------------|-------------|-----|
| wmiexec.py | ✅ Quieter | Fileless, no service created |
| psexec.py | ❌ Noisy | Writes file to disk, creates service |
| Responder | ❌ Noisy | Network poisoning is detectable |
| mimikatz in memory | ✅ Quieter | Nothing written to disk |
| mimikatz on disk | ❌ Noisy | AV catches it immediately |
| Pass the Hash | ⚠️ Medium | Depends on implementation |

## 📖 Learning Path

### For Beginners
1. Start with [Lab Setup Guide](lab-setup.md)
2. Follow [Initial Attack Vectors](01-initial-attack-vectors.md)
3. Practice [Post-Compromise Enumeration](02-post-compromise-enumeration.md)
4. Complete the [VulnNet AD Walkthrough](thm-vulnnet-ad.md)

### For Intermediate Users
1. Study all post-compromise techniques
2. Practice credential dumping and hash cracking
3. Understand domain persistence mechanisms
4. Learn about detection and mitigation

### For Advanced Users
1. Explore high-risk exploits (use responsibly!)
2. Study OPSEC considerations
3. Practice lateral movement techniques
4. Understand Active Directory hardening

## 🔐 Important Notes

### Legal and Ethical Use
- **ONLY use these techniques in authorized environments**
- Obtain proper written authorization before testing
- These techniques are for educational and legitimate security testing purposes only
- Unauthorized access to computer systems is illegal

### Lab Safety
- Always use isolated lab environments
- Never test on production systems
- Some attacks (especially in section 5) can break your lab
- Take snapshots before testing destructive techniques

### Version Information
- NTLM v1: Can be relayed
- NTLM v2: Can be used for CME/LLMNR poisoning
- Always use the latest versions of tools
- Check for patches and updates regularly

## 📝 Prerequisites

### Knowledge Requirements
- Basic understanding of Windows networking
- Familiarity with Active Directory concepts
- Linux command line proficiency
- Basic scripting (PowerShell/Python)

### Hardware Requirements
- Host machine with 16GB+ RAM
- VMware Workstation or VirtualBox
- 100GB+ free disk space
- Network adapter supporting promiscuous mode

### Software Requirements
- Kali Linux (latest version)
- Windows Server (for DC)
- Windows 10/11 (for workstations)
- Impacket suite
- BloodHound + neo4j

## 🤝 Contributing

This guide is based on hands-on lab experience and various CTF challenges. Contributions, corrections, and improvements are welcome.

## 📚 Additional Resources

- [Active Directory Security Blog](https://adsecurity.org/)
- [HackTricks - Active Directory](https://book.hacktricks.xyz/windows-hardening/active-directory-methodology)
- [PJPT Certification Course](https://certifications.tcm-sec.com/pjpt/)
- [TryHackMe AD Rooms](https://tryhackme.com/)

## ⚖️ License

This guide is for educational purposes only. Use responsibly and ethically.

---

**Disclaimer**: The techniques described in this guide should only be used in authorized penetration testing engagements or personal lab environments. Unauthorized access to computer systems is illegal and unethical.
