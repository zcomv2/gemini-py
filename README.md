# gemini-py
A lightweight command-line interface (CLI) for Google Gemini, designed for system administrators, network engineers, and developers.


gemini-py is a minimal, reliable, and dependency-clean Python CLI for interacting with Google’s Gemini 2.x models using the new official google-genai SDK.
It is designed as a stable alternative to the deprecated or broken Gemini clients (such as the old gemini-cli from PyPI) and avoids issues with outdated model names, broken streaming, or unavailable API endpoints.

This tool is ideal for:

Network engineering (iptables, firewall rules, routing, tunneling)

Linux system administration (bash scripting, service configs, automation)

DevOps tasks

Python and shell scripting support

General-purpose technical Q&A in terminal

🚀 Features

No external CLI dependencies

Uses the official modern Gemini SDK (google-genai)

Supports Gemini 2.5 Flash / Flash-Lite / Gemini 2.0 models

Fully self-contained CLI script

API key embedded or environment-based

Handles command-line prompts or stdin input

Outputs clean text and code blocks

Suitable for automated workflows, remote SSH sessions, and scripting environments

Designed for stability and low token usage

📦 Dependencies

Before using gemini-py, install the required Python package:

pip install google-genai

Supported environments:

Debian 12 / 13

Ubuntu 20+

Kali Linux

Any Linux environment with Python ≥ 3.10

Works under root or non-root accounts

🔧 Installation

Copy the script to your system and make it executable.

1. Place the script

Recommended location:

/usr/local/bin/gemini-py

2. Make it executable:
chmod +x /usr/local/bin/gemini-py

3. Insert your Google Gemini API key

Edit the script:

API_KEY = "YOUR_API_KEY_HERE"


Alternatively, you can load the API key from an environment variable (optional):

export GEMINI_API_KEY="YOUR_API_KEY_HERE"

💻 Usage

The CLI accepts prompts either as:

✔️ Command-line argument:
gemini-py "Give me an iptables command to allow SSH from 1.2.3.4 only"

✔️ Piped stdin:
echo "Explain what /etc/ssh/sshd_config does" | gemini-py

✔️ In a script:
result=$(gemini-py "Generate a bash script that checks disk space")
echo "$result"

🧠 Default Behavior

Uses gemini-2.5-flash-lite (or any model you set in the script)

Limits output to avoid token overuse

Includes a lightweight System Prompt to keep responses technical and concise

Adjusts temperature and generation parameters for stable technical output

Automatically cleans extra formatting

🛠 Configuration

Inside the script you will find:

API_KEY = "YOUR_API_KEY"
MODEL_NAME = "gemini-2.5-flash-lite"
MAX_TOKENS = 4096
SYSTEM_PROMPT = "Respond clearly and technically."


You may modify:

✔️ MODEL_NAME

Recommended models:

gemini-2.5-flash-lite (fastest & cheapest)

gemini-2.5-flash

gemini-2.0-flash

✔️ MAX_TOKENS

Increase for longer output.

✔️ SYSTEM_PROMPT

Customize assistant behavior (DevOps, SysAdmin, Security, etc.)

🧪 Example Responses
Request:
gemini-py "Give me an iptables rule to allow SSH only from 1.2.3.4"

Output:
iptables -A INPUT -p tcp --dport 22 -s 1.2.3.4 -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -j DROP

❗ Troubleshooting
❌ Model returns empty output

Increase MAX_TOKENS to at least:

MAX_TOKENS = 4096

❌ Old PyPI gemini-cli conflicts

Remove it:

pip uninstall gemini-cli

❌ Using deprecated SDK (google-generativeai)

Remove it:

pip uninstall google-generativeai


Then reinstall:

pip install google-genai

❌ Permission denied

Ensure executable flag is set:

chmod +x /usr/local/bin/gemini-py

📄 Project Purpose

This project provides a stable, lightweight, terminal-friendly way for developers and sysadmins to access Gemini models without relying on:

Deprecated clients

Broken model defaults

Hidden “inner thoughts” token leakage

Python libraries with outdated model names

Complex Node.js tools

Web browser interfaces

It is designed for real field usage in Linux servers and production CLI environments.

🤝 Contributing

Pull requests are welcome!
If you want to:

Add colorized terminal output

Support streaming

Add model flags

Implement configuration files (/etc/gemini-py.conf)

Extend the System Prompt system

Feel free to open an issue or submit a PR.

📜 License

MIT License
You are free to use, modify, and distribute the script under open-source terms.

🧬 Final Notes

gemini-py exists because many sysadmins need a reliable, modern, no-nonsense CLI AI assistant that works everywhere — even on minimal Linux setups, over SSH, or inside containers.

You now have a fully functional Gemini client that is:

Small

Stable

Modern

Easy to maintain

Perfect for automation
