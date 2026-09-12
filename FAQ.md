# FAQ

## Why is my virtual machine failing to PXE boot?
Ensure that your host virtual switch is correctly bound to a physical network adapter that has active network connectivity, and verify that your DHCP server is actively offering network boot lease options.

## Can I run this tool on Windows Home editions?
Hyper-V is officially supported on Windows Pro, Enterprise, and Education editions. If you are running Windows Home, you may need to enable the Hyper-V package manually via alternative system deployment methods if available.

---

# Release Notes

## v1.0.0 (Initial Release)
* Released the core PowerShell Windows Forms graphical interface.
* Added support for automated vCPU, RAM, and VHDX allocation.
* Implemented Secure Boot toggles for Generation 2 virtual machines.
* Integrated ISO browsing and local file validation.

---

# Contributing

We welcome contributions to **HyperV-Netboot-Manager**! 

## How to Contribute
1. Fork the repository on GitHub.
2. Create a new feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request detailing your enhancements.