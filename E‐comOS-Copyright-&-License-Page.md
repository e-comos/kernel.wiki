# E-comOS Copyright & License Page  
> This document clarifies E-comOS’s copyright ownership, core license rules, and requirements for using/modifying/deriving the project. It focuses on practical questions like *“Do I need to open-source my changes?”* or *“What rules apply if I build a distro with `fuckimage`?”* — no overly legal jargon, just clear guidance.  


## 1. Core Copyright Ownership  
Copyright of E-comOS is held jointly by the **project initiator + all contributors**. Below is a breakdown by content type:  

| Content Type               | Copyright Holder(s)               | Description                                                                 |
|----------------------------|------------------------------------|-----------------------------------------------------------------------------|
| Core Kernel Code (`kernel/`) | Project Initiator             | Includes initial implementations of microkernel core modules (memory management, process scheduling, IPC). |
| User-Space Services (`user/`) | Project Initiator + Contributors   | E.g., VGA display service, basic shell. Contributors retain copyright of their PR code but must authorize it under AGPLv3. |
| Documentation & Wiki       | Project Initiator + Contributors   | Licensed under GNU FDL 1.3 (see Section 2.2). Modifications require preserving original author attribution. |
| 3rd-Party Tools/Services   | Respective 3rd-Party Vendors       | E.g., Cloudflare’s free CDN, LLVM toolchain. Trademarks/copyrights belong to their original owners (see Section 4). |


## 2. Key License Details  
E-comOS uses different licenses for different content types, tailored to their use cases:  

### 2.1 Code (Kernel, User-Space Services, Build Scripts): AGPLv3  
The core license for E-comOS code. You don’t need to read the full legal text — just remember these **3 critical rules** (with examples for clarity):  

- **Rule 1: Open-source if you MODIFY code (and distribute/serve it)**  
  If you modify E-comOS code (kernel OR user-space services) and make the modified version available to others (e.g., share a custom distro, host a downloadable image), you MUST:  
  - Open-source your **full modified code** (not just patches).  
  - License it under AGPLv3 (or a later version).  
  *Example 1*: You tweak the kernel’s scheduling algorithm → If you share the new kernel image, you must publish your modified `kernel/scheduler.c`.  
  *Example 2*: You add a UVC webcam driver to the user-space `device/` folder → If you distribute this driver with `fuckimage`, you must open-source the driver code.  

- **Rule 2: NO closed-source commercial use of modified code**  
  You cannot take modified E-comOS code, make it closed-source, and sell it (e.g., embed modified kernel in a paid industrial system) — unless you open-source all modified code under AGPLv3.  

- **Rule 3: No mixing with incompatible licenses**  
  E-comOS code CANNOT be mixed with code under Unix-related licenses (e.g., BSD, MIT) and re-licensed as “more permissive” (e.g., merging E-comOS kernel code into an MIT-licensed project and calling it MIT-licensed).  


### 2.2 Documentation & Wiki: GNU FDL 1.3  
For all written content (installation guides, dev tutorials, this Copyright Page):  
- You may copy, modify, and share the documentation — but must:  
  1. Preserve original author attribution (e.g., “This document is based on E-comOS Wiki, original author: [Name]”).  
  2. Not edit core information (e.g., you can’t change “AGPLv3 requires open-source” to “AGPLv3 allows closed-source”).  
  3. License your modified version under GNU FDL 1.3 (no re-licensing to closed-source).  


## 3. Critical Distinction: “Modifying User-Space Services” vs. “Using User-Space Interfaces”  
This is the most common confusion — we explicitly separate the two to avoid over-compliance:  

| Scenario                          | Do You Need to Open-Source? | Example                                                                 |
|-----------------------------------|------------------------------|-------------------------------------------------------------------------|
| **Modifying User-Space Services** | YES (if distributed)         | Changing the VGA service’s code to support 4K resolution.              |
| **Using User-Space Interfaces**   | NO (your app stays yours)    | Writing a custom QR-scanning app that calls the VGA service’s `vga_draw_char()` API (no changes to the VGA service itself). |

*Key Takeaway*: If you only **use** E-comOS’s user-space APIs (e.g., IPC, VGA, or shell commands) to build your own app, your app’s copyright remains fully yours — you don’t need to open-source it. You only need to open-source code that modifies E-comOS’s core (kernel/user-space services).  


## 4. 3rd-Party Copyright & Trademark Notes  
E-comOS relies on 3rd-party tools/services — their intellectual property belongs to their owners, and we use them only for legitimate technical purposes:  
- **Toolchain**: LLVM, Clang, QEMU — Copyright held by their respective developers, licensed under their own terms (e.g., LLVM uses Apache 2.0 + LLVM Exception, independent of E-comOS’s license).  
- **Services**: Cloudflare’s free CDN — Trademark of Cloudflare, Inc. We only acknowledge their support; this does not imply a partnership.  
- **Hardware**: Mentions of hardware models (e.g., ThinkPad® X260) or architectures (e.g., ARM®, LoongArch®) are trademarks of their respective manufacturers. Used solely for technical description, not commercial promotion.  


## 5. FAQ (Common Questions)  
1. **Q: I only modified a user-space service (not the kernel) — do I still need to open-source it?**  
   A: Yes — if you distribute the modified service (e.g., include it in a `fuckimage`-built distro). User-space services are part of E-comOS’s licensed code.  

2. **Q: I built a custom distro with `fuckimage` but only use it for myself (no sharing) — do I need to open-source?**  
   A: No — AGPLv3 only applies if you **distribute or publicly serve** the modified version. Pure personal use requires no open-sourcing.  

3. **Q: I want to contribute code — do I need to sign a copyright transfer agreement?**  
   A: No — you retain copyright of your contribution. Just note in your PR: *“I authorize this code under AGPLv3 for E-comOS use”* — you can later reuse this code in other AGPLv3-licensed projects.  


## 6. Contact  
For questions about copyright/licensing, or to report license violations:  
- GitHub Discussions: [e-comos/Discussions](https://github.com/orgs/e-comos/discussions)  
- Email: copyright@ecomos.saladin510-orangeyouhome-erath.online (for copyright-related issues only)  
