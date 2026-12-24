# Satellite-Online - A BA Overlay Panel

![alt text](img/32x32.png)

## Features

+ [x] Enumerate and display all units in game.
+ [x] Display the status of radar. 

![alt text](img/image.png)

## How to use 

1. Download the release from releases page and unzip it to a folder.
2. *(Optional, EAC mode only)* Download `KswordARK.sys` from the official [KSword releases](https://github.com/KSwordDEV/KSword/releases) and copy it into the same folder as the unzipped files. The driver is not included in this project's release.
3. The sturcture of the folder should look like this:
```
Satellite-Online
  ├── ba-worker.exe
  ├── KswordARK.sys
  ├── README.md
  ├── Run-As-Admin.cmd
  ├── rust-it.exe
  └── SHA256SUMS.txt
```

4. Run `Run-As-Admin.cmd` to start the overlay panel. And have fun...

## Declaration & Disclaimer

1. **Purpose and Scope**

- This project is a **personal, non-commercial** study log documenting my own learning process in Windows kernel and memory-management internals. It is intended solely for educational and research purposes.

- This project does not modify any game files, does not patch, hook, or alter any game binaries or data, and does not inject any code into any game process.

2. **Technical Nature of the Program**

- The program is a memory-reading utility that runs in kernel mode (Ring 0) and reads memory belonging to other processes. This is a powerful capability, and it is provided strictly as a learning exercise in operating-system internals.

- The program is read-only with respect to other processes. It does not write to, modify, or manipulate the memory of any process it reads.

- Kernel-mode code carries inherent risk, including system instability, crashes, or data loss. You run it entirely at your own risk.

- You may only use this program on machines and software that you own or that you are explicitly authorized to test. Using it on systems or software without authorization may violate applicable law.

3. **Protection of the Core Program**

- The critical portions of this program are protected by VMProtect. Reverse engineering, decompilation, disassembly, unpacking, tracing, or any other form of analysis of the protected code is strictly prohibited.

- Any form of secondary development, modification, derivative work, repackaging, or redistribution based on this project is strictly prohibited without the author's prior written permission.

- Commercial use of any kind is prohibited. No person or entity may sell, license, monetize, or otherwise exploit this project or its derivatives for commercial gain.

4. **Performance Notice**

- Because of the protection and the nature of kernel-mode memory access, performance may be poor. This is expected and is not a defect. No guarantee is made regarding stability, accuracy, compatibility, or fitness for any particular purpose.

5. **No Warranty**

- This project is provided "AS IS", without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement.

- The author makes no guarantee that the program is error-free, safe, or suitable for your environment.

6. **Limitation of Liability**

- To the maximum extent permitted by law, the author shall not be liable for any direct, indirect, incidental, special, consequential, or punitive damages, including but not limited to account bans, data loss, system damage, hardware damage, loss of profits, or legal consequences arising from the use, misuse, or inability to use this project.

- You assume all responsibility and risk for how you obtain, run, distribute, or rely on this project.

7. **Legal Compliance and User Responsibility**

- You are solely responsible for ensuring that your use of this project complies with all applicable laws and regulations in your jurisdiction, as well as with the terms of service, EULAs, and policies of any software, game, or platform you interact with.


- Laws governing process memory access, reverse engineering, and anti-circumvention vary by country and region. Nothing in this project constitutes legal advice. If you are unsure whether your intended use is lawful, do not use it and consult a qualified professional.

- The author does not endorse, encourage, or condone any use of this project that violates any law, contract, or third-party right.

8. **No Affiliation**

- This project is not affiliated with, endorsed by, sponsored by, or approved by any game developer, publisher, platform, or anti-cheat vendor. All trademarks and intellectual property referenced remain the property of their respective owners.

9. **Takedown and Contact**

- If you are a rights holder and believe this project infringes your rights, please contact the author and any allegedly infringing content will be reviewed and removed promptly.

- This declaration may be updated at any time without notice; continued use constitutes acceptance of the latest version.

10. **Acceptance**

- By downloading, running, or otherwise using this project, you acknowledge that you have read, understood, and agreed to this declaration in its entirety. If you do not agree, do not use this project.

## Third-Party Component (Not Included)

This project does not include or redistribute `KswordARK.sys`. The optional EAC mode requires `KswordARK.sys`, which you obtain separately from the official KSword releases: https://github.com/KSwordDEV/KSword/releases

`KswordARK.sys` is part of the KSword project and is licensed under the
KSword Community Source License v1.6(SPDX: `LicenseRef-KSword-Community-Source-1.6`):
https://github.com/KSwordDEV/KSword/blob/main/LICENSE