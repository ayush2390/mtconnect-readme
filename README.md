# 🚀 MTConnect C++ Agent
A modern and extensible C++ implementation of the MTConnect standard, designed to act as the data-delivery backbone between industrial machines and client applications such as MES systems, dashboards, and analytics platforms. The agent collects data through adapters (SHDR, MQTT, JSON), normalizes it using Device XML definitions, and exposes it via HTTP in a highly structured format that aligns with the MTConnect specification.

The MTConnect C++ Agent is battle-tested in real manufacturing environments and is the most widely deployed reference implementation of the MTConnect standard.

---

# 📑 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Quick Start](#quick-start)
- [Installation](#installation)
  - [Linux Build](#linux-build)
  - [Windows Build](#windows-build)
  - [macOS Build](#macos-build)
- [Basic Configuration](#basic-configuration)
- [Advanced Configuration](#advanced-configuration)
  - [Multiple Adapters](#multiple-adapters)
  - [HTTP & TLS](#http--tls)
  - [MQTT](#mqtt)
  - [Ruby Extensions](#ruby-extensions)
- [Sample Outputs](#sample-outputs)
- [Directory Structure](#directory-structure)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [Version History](#version-history)
- [Useful Links](#useful-links)
- [License](#license)

---

# 🧭 Overview

The MTConnect Agent acts as the intermediary between raw machine data and higher-level software systems that require structured, contextualized insights. It transforms messy, vendor-specific machine signals into clean, semantic MTConnect XML/JSON outputs. The agent follows a one-way, read-only information model, meaning it never sends instructions back to machines—making it safe and easy to integrate into existing manufacturing setups.

By handling multiple adapters, buffering high-frequency data, supporting secure communication, and offering real-time streaming capabilities, the agent is suitable for both small machine shops and enterprise-level Industry 4.0 deployments.

---

# ⭐ Key Features

### 🔌 Wide Input Support
- SHDR adapters for CNC interoperability  
- MQTT ingestion for IoT environments  
- Native JSON input for modern sensors and custom connectors  

### 🌐 Flexible Output Options
- HTTP server for `/probe`, `/current`, `/sample`, `/assets`
- WebSocket streaming for real-time dashboards
- TLS support for secure communication  

### 🧠 Extensibility
- Ruby-based scripting for custom transformation pipelines  
- Modular components allowing custom adapters  
- Namespace support for extended functionality  

### ⚙️ Industrial-Grade Infrastructure
- High-performance circular buffer for storing samples  
- Cross-platform support (Windows, Linux, macOS)  
- Low-overhead runtime for embedded or resource-constrained machines  

---

# 🧱 Architecture

```
              +-------------------------+
              |      Client Layer       |
              |  MES, Dashboards, Apps  |
              +-----------+-------------+
                          |
                HTTP / WebSockets / TLS
                          |
               +----------v----------+
               |   MTConnect Agent   |
               |   (C++ Reference)   |
               +-----+--------+------+
                     |        |
        Normalization &    Buffering
                     |
      +--------------+-----------------+
      |                                |
   SHDR Adapters                     MQTT Broker
      |                                |
Raw Machine Signals         Sensor/Device Messages
```

---

# ⚡ Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/mtconnect/cppagent.git
cd cppagent
```

### 2. Build Using Conan
```bash
conan create . --build=missing
```

### 3. Create a Minimal Configuration
```txt
Devices = Devices.xml
Port = 5000

Adapters {
  MyCNC {
    Host = localhost
    Port = 7878
  }
}
```

### 4. Run the Agent
```bash
./agent run agent.cfg
```

### 5. Verify Output
- http://localhost:5000/probe  
- http://localhost:5000/current  
- http://localhost:5000/sample  

---

# 🛠 Installation

## Linux Build
```bash
sudo apt-get install build-essential cmake libssl-dev libcurl4-openssl-dev
conan install . --build=missing
cmake --preset conan-release
cmake --build build-release
```

---

## Windows Build
```powershell
conan install . --build=missing
cmake --preset conan-release
cmake --build build-release --config Release
```

---

## macOS Build
```bash
brew install cmake openssl conan
conan install . --build=missing
cmake --preset conan-release
cmake --build build-release
```

---

# 🔧 Basic Configuration

Every MTConnect Agent requires:

### **1. Devices.xml**
Defines machine structure, components, axes, and DataItems.

### **2. agent.cfg**
Controls networking, buffers, adapters, services.

Example:
```
Devices = Devices.xml
Port = 5000
AllowPut = true
Buffersize = 131072
```

---

# 🔧 Advanced Configuration

## Multiple Adapters
```
Adapters {
  Mill1 { Host = 10.0.0.10 Port = 7878 }
  Lathe1 { Host = 10.0.0.20 Port = 7879 }
  Router { Host = router.local Port = 9000 }
}
```

---

## HTTP & TLS
```
TlsDefaults {
  PrivateKeyFile = server.key
  CertificateFile = server.crt
  VerifyClientCertificate = true
}
```

---

## MQTT
```
Mqtt2Service {
  Host = tcp://broker:1883
  Topics = factory/mtconnect/#
  ClientId = agent01
}
```

---

## Ruby Extensions
```
RubyScriptPath = scripts
```

---

# 📤 Sample Outputs

### /probe
```xml
<Device id="dev1" name="CNC1">
  <Components>
    <Axes>...</Axes>
  </Components>
</Device>
```

### /current
```xml
<Position dataItemId="X">12.345</Position>
```

### /sample
```xml
<CuttingSpeed timestamp="...">3500</CuttingSpeed>
```

---

# 📁 Directory Structure

```
cppagent/
├── agent/
├── adapters/
├── mqtt/
├── scripts/
├── test/
├── samples/
└── web/
```

---

# 🩺 Troubleshooting

| Issue | Cause | Solution |
|-------|--------|----------|
| Missing data | Adapter not connected | Check host/port |
| Device not found | Wrong Devices.xml | Fix file path |
| MQTT ignored | Wrong topic | Check configuration |
| TLS errors | Bad certs | Regenerate certificates |

---

# 🤝 Contributing

1. Fork the repository  
2. Create a feature branch  
3. Add/update tests  
4. Ensure builds pass  
5. Submit PR  

---

# 📝 Version History

### v2.5
- Added new MQTT ingest pipeline  
- Improved Ruby extension lifecycle  
- Updated TLS handling  
- Better error logs  

---

# 🔗 Useful Links

- https://mtconnect.org  
- https://github.com/mtconnect  
- https://github.com/mtconnect/adapter  

---

# 📄 License

Apache License 2.0
