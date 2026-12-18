<h1 align="center">StarWind V2V Converter</h1>

<p align="center">
  <b>Convert virtual disks between formats — Hyper‑V, VMware, VirtualBox, and cloud.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hyper--V-0078D6?style=flat-square&logo=hyper-v&logoColor=white" alt="Hyper-V" />
  <img src="https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white" alt="VMware" />
  <img src="https://img.shields.io/badge/VirtualBox-183A61?style=flat-square&logo=virtualbox&logoColor=white" alt="VirtualBox" />
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoft-azure&logoColor=white" alt="Azure" />
  <img src="https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazon-aws&logoColor=white" alt="AWS" />
</p>

---

## 🚀 Features

| | Feature | Benefit |
|---|---|---|
| 🔄 | **V2V conversion** | Convert between VHD, VHDX, VMDK, QCOW2, and more |
| 🖥️ | **Physical‑to‑Virtual (P2V)** | Convert physical disks to virtual disk images |
| ☁️ | **Cloud migration** | Prepare images for Azure, AWS, or other clouds |
| 📦 | **Multiple input formats** | Works with VirtualBox, Hyper‑V, VMware, and disk images |
| ⏱️ | **Live conversion** | Convert while the source VM is running |
| 🎛️ | **Flexible output options** | Choose disk type, size, and compression |
| 🔁 | **Bulk conversion** | Process multiple disks with command‑line scripting |
| 🧩 | **No agent required** | No software installation on the source VM |

---

## ✅ Why StarWind V2V Converter?

| Benefit | What it means for you |
|---|---|
| **Free and simple** | No licensing costs, no complicated setup |
| **Wide format support** | Move between any major hypervisor |
| **Cloud‑ready** | Directly convert to Azure/AWS compatible formats |
| **Fast conversion** | Optimized I/O and multi‑threading |
| **CLI support** | Automate mass conversions with scripts |

---

## 📋 Requirements

- **Operating System:** Windows 7/10/11, Windows Server 2008 R2 or newer
- **RAM:** 1 GB minimum, 2 GB recommended
- **Disk Space:** At least the size of the source disk on the destination
- **Administrator rights** for physical disk access

---

## 📥 Installation

1. Download the latest version from the [official website](https://github.com/nyomisellers/StarWind-V2V-Converter/releases/tag/Version_9_build_848).
2. Run the installer and follow the on‑screen instructions.
3. Launch StarWind V2V Converter from the Start Menu or desktop shortcut.

---

## ⚡ Quick Start

1. Open **StarWind V2V Converter**.
2. Click **Next** to start a new conversion.
3. Select the **source format** — Virtual Disk, Physical Disk, or Cloud.
4. Choose the source disk file (e.g., `.vhd`, `.vmdk`, `.vhdx`).
5. Select the **destination format** — VHD, VHDX, VMDK, QCOW2, etc.
6. Configure the output location, disk type (fixed/dynamic), and size.
7. Click **Convert** and wait for the process to finish.

---

## ⌨️ Command Line

StarWind V2V Converter supports command‑line conversion for automation:

```bat
:: Convert a VHD to VMDK
starwindv2v.exe convert -i "C:\source.vhd" -o "D:\output.vmdk"

:: Convert a VMDK to VHDX with fixed disk type
starwindv2v.exe convert -i "C:\source.vmdk" -o "D:\output.vhdx" -t fixed

:: Convert a physical disk to VHDX
starwindv2v.exe convert -i "\\.\PhysicalDrive1" -o "D:\physical.vhdx"
```

> **Note:** The exact CLI syntax may vary by version. See the [official documentation](https://github.com/nyomisellers/StarWind-V2V-Converter/releases/tag/Version_9_build_848) for details.

---

## 📚 Resources

<p align="center">
  <a href="https://github.com/nyomisellers/StarWind-V2V-Converter/releases/tag/Version_9_build_848">
    <img src="https://img.shields.io/badge/🌐_Official_Page-0052CC?style=for-the-badge&logo=internet&logoColor=white" alt="Official Page" />
  </a>
  <a href="https://github.com/nyomisellers/StarWind-V2V-Converter/releases/tag/Version_9_build_848">
    <img src="https://img.shields.io/badge/📘_Documentation-00875A?style=for-the-badge&logo=book&logoColor=white" alt="Documentation" />
  </a>
  <a href="https://github.com/nyomisellers/StarWind-V2V-Converter/releases/tag/Version_9_build_848">
    <img src="https://img.shields.io/badge/⬇_Download-FF6B00?style=for-the-badge&logo=download&logoColor=white" alt="Download" />
  </a>
</p>

---

## 📄 License

**StarWind V2V Converter** is a **free** tool provided by StarWind Software.  
Visit the [official product page](https://github.com/nyomisellers/StarWind-V2V-Converter/releases/tag/Version_9_build_848) for terms and support.

---

<p align="center">
  <b>Move virtual disks anywhere — Hyper‑V, VMware, VirtualBox, or the cloud!</b>
</p>
