# Known limitations · 1.0.0 RC2.1, Build 10007

- **Installer availability:** no public binaries. LGPL and Microsoft redistribution requirements and security screening remain open.
- **Windows x64:** Build 10007 was exercised in a Windows 11 Arm64 VMware guest under x64 emulation. That result does not establish broad native Windows x64, upgrade or minimum-version coverage. The candidate is unsigned and may show SmartScreen or unknown-publisher warnings.
- **macOS Apple Silicon:** native interaction was exercised on Apple Silicon. Intel support is not claimed; narrow-window and native input latency coverage is incomplete. The candidate is not notarized and macOS Gatekeeper may block it.
- **Device coverage:** SSH connectivity, structured parsing and genuine-device testing are different checks. Lab captures and fixtures are not vendor certification. Historical evidence does not confirm current state.
- **Local records:** session logs and protected credentials can be retained. Do not assume uninstall erases them. Use simulated or disposable data where possible.
- **Security:** keep Gatekeeper, SmartScreen and antivirus enabled. Report suspected vulnerabilities to [netdeckai@gmail.com](mailto:netdeckai@gmail.com), not public Issues.
