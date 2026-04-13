# Splunk Commands Summary

This file contains all important Splunk commands used in the lab with simple explanations.

---

## 1. Search Domain

```
index=botsv1 imreallynotbatman.com
```

**Explanation:**

* Search all logs
* Find this domain

**Why:**

* To see attack activity

---

## 2. HTTP Traffic Logs

```
index=botsv1 imreallynotbatman.com sourcetype=stream:http
```

**Explanation:**

* Show HTTP traffic only

**Why:**

* To see web requests

---

## 3. IDS Alerts (Suricata)

```
index=botsv1 imreallynotbatman.com src=40.80.148.42 sourcetype=suricata
```

**Explanation:**

* Show alerts from IDS
* Filter by attacker IP

**Why:**

* To detect attack type

---

## 4. Count Requests per IP

```
index=botsv1 imreallynotbatman.com sourcetype=stream* | stats count(src_ip) as Requests by src_ip | sort - Requests
```

**Explanation:**

* Count requests per IP
* Sort from high to low

**Why:**

* Find most active attacker

---

## 5. Traffic to Server

```
index=botsv1 sourcetype=stream:http dest_ip="192.168.250.70"
```

**Explanation:**

* Show traffic to server

**Why:**

* See who connects to server

---

## 6. POST Requests (Login)

```
index=botsv1 sourcetype=stream:http dest_ip="192.168.250.70" http_method=POST
```

**Explanation:**

* Show POST requests (send data)

**Why:**

* Detect login attempts

---

## 7. Admin Login Page

```
index=botsv1 imreallynotbatman.com sourcetype=stream:http dest_ip="192.168.250.70" uri="/joomla/administrator/index.php"
```

**Explanation:**

* Show login page traffic

**Why:**

* Detect brute force attack

---

## 8. Show Important Fields

```
| table _time uri src_ip dest_ip form_data
```

**Explanation:**

* Show clean table

**Why:**

* Easy to read logs

---

## 9. Extract Passwords (Regex)

```
| rex field=form_data "passwd=(?<creds>\w+)"
```

**Explanation:**

* Extract passwords

**Why:**

* Analyze brute force

---

## 10. Show IP and Passwords

```
| table src_ip creds
```

**Explanation:**

* Show IP + password

**Why:**

* Understand attack

---

## 11. Find Uploaded Files

```
index=botsv1 sourcetype=stream:http dest_ip="192.168.250.70" *.exe
```

**Explanation:**

* Search .exe files

**Why:**

* Find malware

---

## 12. Search File Everywhere

```
index=botsv1 "3791.exe"
```

**Explanation:**

* Search file in all logs

**Why:**

* Track file activity

---

## 13. Check Execution (Sysmon)

```
index=botsv1 "3791.exe" sourcetype="XmlWinEventLog" EventCode=1
```

**Explanation:**

* EventCode=1 = program run

**Why:**

* Confirm execution

---

## 14. Outbound Traffic

```
index=botsv1 src=192.168.250.70 sourcetype=suricata
```

**Explanation:**

* Traffic from server

**Why:**

* Detect suspicious connection

---

## 15. Find Defacement File

```
index=botsv1 url="/poisonivy-is-coming-for-you-batman.jpeg" dest_ip="192.168.250.70"
```

**Explanation:**

* Search image file

**Why:**

* Find defacement

---

## 16. Command & Control (C2)

```
index=botsv1 sourcetype=stream:http dest_ip=23.22.63.114 "poisonivy-is-coming-for-you-batman.jpeg"
```

**Explanation:**

* Show communication with attacker

**Why:**

* Detect C2 server

---

## Final Idea

* Logs = history
* Splunk = search tool
* Search = find attacker
* Filter = reduce data
* Analyze = understand attack
