# 🚀 DPI Analyzer — Multithreaded Deep Packet Inspection Engine

A Python-based Deep Packet Inspection (DPI) system capable of analyzing PCAP network traffic, extracting TLS SNI information, classifying applications, and generating traffic analytics using a multithreaded packet processing pipeline.

This project demonstrates practical concepts used in:

* Network traffic monitoring
* Cybersecurity tools
* Intrusion detection systems
* Traffic classification engines
* Enterprise firewall architectures

---

# ✨ Features

✅ Multithreaded packet processing
✅ PCAP traffic analysis
✅ TLS SNI extraction
✅ Application classification
✅ Connection tracking
✅ Traffic statistics generation
✅ Rule-based filtering engine
✅ Threat detection support
✅ HTTP / HTTPS / DNS protocol detection

---

# 🛠️ Tech Stack

* Python 3
* dpkt
* threading
* PCAP
* Wireshark
* Network Protocol Analysis

---

# 📂 Project Structure

```bash
DPI_analyzer/

├── mt_dpi_engine.py
├── packet_parser.py
├── pcap_reader.py
├── sni_extractor.py
├── app_classifier.py
├── connection_tracker.py
├── traffic_stats.py
├── threat_detector.py
├── rule_engine.py
├── output_writer.py
├── thread_safe_queue.py
├── fast_path.py
├── load_balancer.py
├── run_mt.py
└── test_dpi.pcap
```

---

# ⚙️ How It Works

The analyzer processes packets through multiple stages:

```text
PCAP File
   ↓
Packet Reader
   ↓
Packet Parser
   ↓
TLS SNI Extraction
   ↓
Application Classification
   ↓
Rule Engine
   ↓
Traffic Statistics + Reports
```

---

# 🔍 Supported Detection

The system can identify traffic from services such as:

* Google
* YouTube
* Facebook
* Instagram
* Netflix
* Discord
* GitHub
* Telegram
* Spotify
* Amazon
* TikTok
* DNS / HTTP / HTTPS traffic

using TLS SNI extraction and protocol analysis.

---

# ▶️ Running the Project

## 1️⃣ Create Virtual Environment

```bash
python -m venv venv
```

Activate environment:

### Linux / WSL

```bash
source venv/bin/activate
```

### Windows

```bash
venv\Scripts\activate
```

---

## 2️⃣ Install Dependencies

```bash
pip install dpkt
```

---

## 3️⃣ Run Analyzer

```bash
python run_mt.py test_dpi.pcap output.pcap
```

OR analyze your own capture:

```bash
python run_mt.py mytraffic.pcap analyzed_output.pcap
```

---

# 📊 Example Output

```text
[Worker 0] 192.168.1.100 -> 142.250.185.206
APP: GOOGLE
SNI: www.google.com
DECISION: ALLOW
```

The analyzer generates:

* Connection summaries
* Traffic statistics
* Protocol analytics
* Application detection reports
* Allow / Monitor decisions

---

# 🌐 Capturing Real Traffic

You can generate your own `.pcap` traffic using Wireshark.

1. Start capture in Wireshark
2. Browse websites/apps
3. Save capture as `.pcap`
4. Run the analyzer on the capture file

---

# 🔮 Future Improvements

* Real-time packet sniffing
* Flask monitoring dashboard
* Machine learning traffic classification
* Advanced threat detection
* GeoIP analysis
* Distributed DPI processing

---

# 📚 Learning Outcomes

This project helped in understanding:

* TCP/IP networking
* Packet parsing
* TLS handshake analysis
* Multithreading
* Traffic analytics
* Deep Packet Inspection concepts
* Cybersecurity monitoring systems

---

# ⭐ Repository Goal

This repository is built for educational and portfolio purposes to demonstrate practical networking and cybersecurity concepts using Python.
