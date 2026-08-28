cat > lab-setup/instalacion-vm.md << 'EOF'
# Lab Setup: Virtual Machine Installation

## Why KVM/QEMU over VirtualBox or VMware

When setting up the lab environment for this project, three virtualization options were evaluated: VirtualBox, VMware Workstation Player, and KVM/QEMU via virt-manager.

VirtualBox and VMware both rely on external kernel modules (`vboxdrv` and `vmmon` respectively) that must be recompiled every time the host kernel updates. On Fedora, which follows a rolling-release-like update cadence, this becomes a recurring maintenance burden. Additionally, both tools require extra configuration when Secure Boot is enabled, involving module signing and MOK enrollment.

KVM (Kernel-based Virtual Machine) is built directly into the Linux kernel. On a Fedora host, it requires no external modules, no recompilation on kernel updates, and no Secure Boot workarounds. Performance is also closer to native execution since the hypervisor operates at the kernel level. For a lab environment running on hardware with limited RAM (8 GB), this reduction in overhead is meaningful.

VMware Workstation Player also changed its licensing terms in 2024, making it no longer fully free for all use cases. KVM with virt-manager is entirely free and open source.

For these reasons, KVM/QEMU managed through virt-manager was selected as the virtualization platform for this lab.

---

## Host System Specifications

- **Device:** Huawei MateBook D15
- **CPU:** AMD Ryzen 5 (8 threads, SVM enabled)
- **RAM:** 8 GB
- **OS:** Fedora Linux (64-bit)

---

## Prerequisites

### Verify hardware virtualization is enabled

```bash
egrep -c '(svm|vmx)' /proc/cpuinfo
```

A value greater than 0 confirms that AMD SVM (virtualization) is active. No BIOS changes were required on this hardware.

### Install the virtualization stack

```bash
sudo dnf install @virtualization
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt $USER
```

Log out and back in after running these commands so the group membership takes effect.

### Verify the environment is ready

```bash
virt-host-validate
```

All QEMU lines should show PASS. Any warnings related to LXC or AMD SEV can be safely ignored for this lab.

---

## Virtual Machines Used

| VM | Role | RAM Allocated |
|---|---|---|
| Kali Linux 2026.2 | Attacker | 2048 MB |
| Metasploitable2 | Linux victim (enumeration phases) | 512 MB |
| Windows 11 Enterprise Evaluation | Windows victim (exploitation phase) | 3072 MB |

**Important:** Never run all three VMs simultaneously on an 8 GB host. Run Kali + Metasploitable2 for enumeration phases, and Kali + Windows 11 for the exploitation phase.

---

## Disk Image Preparation

Kali Linux was downloaded as a VirtualBox image (`.vdi`) and Metasploitable2 as a VMware image (`.vmdk`). Both were converted to the QEMU-native format before importing:

```bash
# Kali (from .vdi)
qemu-img convert -O qcow2 kali-linux-2026.2-virtualbox-amd64.vdi kali.qcow2

# Metasploitable2 (from .vmdk)
qemu-img convert -O qcow2 Metasploitable.vmdk metasploitable2.qcow2
```

Windows 11 was downloaded as an ISO directly from the Microsoft Evaluation Center and does not require conversion.

All disk images were moved to `/var/lib/libvirt/images/` so that libvirt has the necessary permissions to access them:

```bash
sudo mv kali.qcow2 /var/lib/libvirt/images/
sudo mv metasploitable2.qcow2 /var/lib/libvirt/images/
sudo mv windows11.iso /var/lib/libvirt/images/
```

---

## Isolated Network Setup

To keep all lab traffic isolated from the host network and the internet, a dedicated internal virtual network was created:

```bash
sudo virsh net-define /dev/stdin << EOF
<network>
  <name>lab-aislado</name>
  <ip address="192.168.100.1" netmask="255.255.255.0">
    <dhcp>
      <range start="192.168.100.2" end="192.168.100.254"/>
    </dhcp>
  </ip>
</network>
EOF

sudo virsh net-start lab-aislado
sudo virsh net-autostart lab-aislado
```

Each VM was configured to use this network (`lab-aislado`) instead of the default NAT interface. This ensures no traffic from the lab reaches the real network.

---

## VM Creation

VMs were created through virt-manager using **Import existing disk image**. Key settings per VM:

**Kali Linux**
- Source image: `/var/lib/libvirt/images/kali.qcow2`
- OS: Debian 12
- RAM: 2048 MB / CPUs: 2
- Network: lab-aislado

**Metasploitable2**
- Source image: `/var/lib/libvirt/images/metasploitable2.qcow2`
- OS: Linux generic
- RAM: 512 MB / CPUs: 1
- Network: lab-aislado

**Windows 11 Evaluation**
- Installation media: `/var/lib/libvirt/images/windows11.iso`
- OS: Windows 11
- RAM: 3072 MB / CPUs: 2
- Network: lab-aislado

---

## Snapshots

Before running any demo or practice session, take a snapshot of each VM:

```bash
sudo virsh snapshot-create-as kali estado-inicial
sudo virsh snapshot-create-as metasploitable2 estado-inicial
```

To restore a VM to its clean state at any point:

```bash
sudo virsh snapshot-revert kali estado-inicial
```

---

## Notes for Windows and Other Linux Users

This setup was performed on Fedora Linux. Team members on other systems can replicate the lab using:

- **Windows host:** Use VirtualBox (download from virtualbox.org) and import the same `.ova` files. Network configuration equivalent to `lab-aislado` is called **Internal Network** in VirtualBox settings.
- **Ubuntu/Debian host:** Replace `dnf` with `apt` for package installation. The rest of the commands are identical.
- **macOS host:** Use UTM (free) or VMware Fusion as the hypervisor.

The disk images and ISO files are not included in this repository due to their size. Download links and conversion commands are documented above.
EOF