# T-Pot Honeypot Lab

This project is a hands-on blue-team lab where I deployed the T-Pot multi-honeypot platform, attacked it from a separate Kali Linux machine, and then analyzed everything the honeypots captured using Kibana. My goal was to practice the workflow a SOC analyst actually works through day to day: stand up a detection system, generate real attack activity against it, and then investigate what shows up in the logs.

I chose T-Pot because it bundles more than twenty different honeypot services together and ships all of the captured data into an Elastic Stack (Elasticsearch, Logstash and Kibana). That gave me a realistic environment to work with both the offensive side and the defensive side in a single lab, without needing expensive hardware or exposing anything to the internet.

**Skills demonstrated:** detection engineering, SIEM and log analysis with Elasticsearch and Kibana, intrusion detection with Suricata, honeypot and deception concepts, Docker container management, Linux administration and troubleshooting, and attack simulation using Nmap, Hydra and Nikto.

**Environment:** T-Pot 24.04.1, Ubuntu Server, Kali Linux, Docker, Suricata, Elasticsearch and Kibana, all running in VMware on an isolated host-only network.

> This lab was built for educational purposes. Every attack was performed against my own honeypot on a closed network that was never exposed to the public internet.

---

## What I built and did

I started by installing a fresh Ubuntu Server virtual machine and deploying T-Pot on top of it, which spins up around forty Docker containers covering honeypots, an intrusion detection engine, and the full logging and visualization stack. On a second virtual machine I ran Kali Linux, configured on the same host-only network so that it could reach the honeypot but nothing could reach either machine from outside.

Once the environment was running, I simulated a series of attacks from Kali to see how the honeypot would react and what it would record. I used Nmap for port scanning and service discovery, Hydra with the rockyou wordlist for SSH brute-force attempts, and Nikto for web vulnerability scanning. Each of these produced activity that the honeypots captured and forwarded into Elasticsearch in real time.

The most important part of the project was the analysis. In Kibana I created a data view over the captured indices and used KQL queries to filter the noise down to what mattered, for example isolating the Cowrie SSH honeypot events to pull out the exact usernames and passwords the brute-force attack tried, and filtering on the Suricata alert events to review the intrusion detections by category and severity.

---

## Results

By the end of the lab the stack had captured a substantial amount of activity:

| Source | What it captured |
|:---|:---|
| Elasticsearch | Over 307,000 events indexed and searchable |
| Suricata (IDS) | 893 intrusion alerts, categorized by signature and severity |
| Cowrie (SSH/Telnet) | 419 brute-force login attempts, with the attempted credentials logged |

---

## Evidence

**The T-Pot web interface, showing the full stack running and its available tools.**
![T-Pot landing page](screenshots/01-tpot-landing.png)

**Kibana Discover with over 307,000 events indexed. The spike in the histogram marks the attack session.**
![Kibana Discover](screenshots/02-kibana-discover.png)

**The Cowrie honeypot capturing brute-force login attempts, showing the usernames and passwords Hydra tried against it.**
![Cowrie login attempts](screenshots/03-cowrie-logins.png)

**Suricata intrusion detection alerts, filtered by category, signature and severity.**
![Suricata alerts](screenshots/04-suricata-alerts.png)

**The full container stack running, roughly forty Docker containers, verified with docker ps.**
![docker ps](screenshots/05-docker-ps.png)

---

## What I learned

The part of this project that taught me the most was not the attacks themselves, which only took a few minutes to run, but the troubleshooting required to get the environment stable. I spent most of my time debugging Docker container dependencies, reading container logs to understand why services were failing, and tracing a configuration bug where the deployment was reading its environment file from the wrong location. Working through those failures gave me a much better understanding of how the pieces fit together than a clean install ever would have.

Running the attacks from Kali and then immediately seeing how they appeared inside the defensive tooling was also valuable. It made the connection between an attacker's actions and an analyst's view very concrete, which is exactly the perspective I want to build for a SOC role.

Finally, I saw how much visibility a honeypot provides for very little configuration. With almost no tuning, the platform captured credentials, scanning activity, payloads and IDS alerts automatically. One detail worth noting is that because the attacks came from a private lab address, the geographic attack map stayed empty, since it only plots public internet addresses. All of the data was still fully available in Kibana and the logs, which is where the real analysis happens anyway.

---

<details>
<summary><b>Setup reference (click to expand)</b></summary>

The official T-Pot documentation covers full installation. These are the key commands and the specific issues I ran into.

```bash
# Install on Ubuntu Server
sudo apt install git curl -y
git clone https://github.com/telekom-security/tpotce
cd tpotce
sudo ./install.sh
```

Issues worth knowing about before you start:

* The deployment reads its `.env` configuration file relative to the project directory, not from the location the setup script writes it to. This mismatch leaves the web user unset and sends the init container into a crash loop.
* The platform needs at least 8 GB of RAM. Anything less causes containers to be killed by the out-of-memory process, which shows up as exit code 137.
* After installation the administrative SSH service moves to port 64295, and the web interface runs over HTTPS on port 64297.
* Kibana and Elasticsearch take a few minutes to become healthy on the first boot, so the dashboard is not immediately reachable.

Attack simulation from Kali:

```bash
nmap -F <target-ip>
hydra -l root -P /tmp/short.txt <target-ip> ssh -t 4 -V
nikto -h http://<target-ip>
```

</details>
