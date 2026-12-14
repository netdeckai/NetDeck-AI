# Known limitations · 1.0.0 RC2.1, Build 10008

- **Installer availability:** [Public beta for evaluation only](https://github.com/netdeckai/NetDeck-AI/releases/tag/v1.0.0-rc2.1.10008). Release assets include the license materials and checksums.
- **Windows x64:** Build 10008 was exercised on Windows 11 ARM64 under x64 emulation. Physical Intel/AMD validation and broad minimum-version coverage remain pending. Install the Microsoft Visual C++ x64 runtime and WebView2 if needed; restart Windows if requested. The candidate is unsigned and may show SmartScreen or unknown-publisher warnings.
- **macOS Apple Silicon:** native interaction was exercised on Apple Silicon. Intel support is not claimed; narrow-window and native input latency coverage is incomplete. The candidate is not notarized and macOS Gatekeeper may block it.
- **Device coverage:** SSH connectivity, structured parsing and genuine-device testing are different checks. Lab captures and fixtures are not vendor certification. Historical evidence does not confirm current state.
- **Local records:** session logs and protected credentials can be retained. Do not assume uninstall erases them. Use simulated or disposable data where possible.
- **Security:** keep Gatekeeper, SmartScreen and antivirus enabled. Report suspected vulnerabilities to [netdeckai@gmail.com](mailto:netdeckai@gmail.com), not public Issues.
