# Incident Report - Website Defacement Attack

## Executive Summary
A cyber attack targeted Wayne Enterprises and resulted in website defacement.

## Attack Timeline
1. Reconnaissance → Scanning with Acunetix
2. Exploitation → Brute force attack
3. Installation → Malware uploaded
4. Command & Control → External communication
5. Action → Website defacement

## Key Indicators (IOCs)
- IP: 40.80.148.42
- IP: 23.22.63.114
- Domain: prankglassinebracket.jumpingcrab.com
- File: 3791.exe
- Hash: c99131e0169171935c5ac32615ed6261

## Root Cause
Weak password allowed brute-force attack.

## Impact
Website defaced and system compromised.

## Recommendations
- Strong password policy
- Multi-Factor Authentication
- SIEM monitoring
- Regular patching