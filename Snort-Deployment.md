### Goal

- Deploy Snort as an intrustion detection system on pfSense to monitor traffic on the Trusted zone. Test it with real scan traffic.

### What I Did

- Installed the Snort package on pfSense through the Package Manager.
- Registered for a free Oinkcode and entered it in Global Settings.
- Downloaded the rule sets from the Updates tab.
- Added Snort to the TRUSTED interface.
- Enabled Send Alerts to System Log and Packet Captures.
- Left Block Offenders disabled so Snort only detects and logs while I test.
- Enabled snort_attack-responses.rules, snort_backdoor.rules, snort_bad-traffic.rules, snort_ddos.rules, snort_dos.rules.
- I ran two Nmap scans against pfSense's Trusted interface.

```sudo nmap -sS 192.168.10.1```

- Snort did not log any alert for this scan.
- The default rule categories I enabled do not detect SYN scanning.

```sudo nmap -A -T4 192.168.10.1```

- Snort logged one alert:

```GID:SID 119:31 (http_inspect) UNKNOWN METHOD```

- The alert was TCP from 192.168.10.100 to 192.168.10.1 on port 80, priority 3.
- The HTTP inspector flagged a non-standard HTTP method.
- This alert came from HTTP inspection, not from scan detection, so neither scan was detected as a scan.
- The default categories I enabled do not detect SYN scans.
- I wrote a custom rule to detect SYN scans by connection rate.

```alert tcp any any -> $HOME_NET any (msg:"Possible TCP SYN scan"; flags:S; detection_filter: track by_src, count 20, seconds 5; sid:1000002; rev:1;)```

- The rule alerts when one source sends twenty SYN packets within five seconds.
- I reran the scan and the rule fired.
- The alerts showed one source port hitting many different destination ports within the same second.
- The rule alerted on every packet past the threshold.
- I then changed ```detection_filter``` to ```threshold``` with ```type both``` so it alerts once per five second window.

```alert tcp any any -> $HOME_NET any (msg:"Possible TCP SYN scan"; flags:S; threshold: type both, track by_src, count 20, seconds 5; sid:1000002; rev:2;)```

- I cleared the old alerts and reran the same scan.
- The scan produced two alerts instead of dozens.

### Limitations

- A slow scan would stay under the threshold.
- The rule only covers TCP, so UDP and ICMP scans are not detected.
- Snort only monitors the Trusted interface.

### Next Steps

- Generate attack traffic from Kali.
- Add Snort to the IoT and Guest interfaces.
- Write more custom rules.
