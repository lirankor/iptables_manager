# iptables Manager

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Python 3.6+](https://img.shields.io/badge/python-3.6%2B-blue.svg)](https://www.python.org/downloads/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/lirankor/iptables_manager/pulls)

> A simple, interactive CLI tool for managing iptables firewall rules on Linux — no need to memorize complex commands.
>
> ## Why?
>
> Managing iptables directly means writing long, error-prone commands. This script wraps the most common operations behind an interactive menu so you can add, edit, delete, and list firewall rules in seconds.
>
> ## Features
>
> - **Interactive menu** — navigate with numbered options, no flags to remember
> - - **ACCEPT / DROP rules** — define rules by IP address, port, and comment
>   - - **Input validation** — catches invalid IPs and port ranges before they reach iptables
>     - - **List & inspect** — view all INPUT chain rules in a readable format
>       - - **Zero dependencies** — pure Python, uses only the standard library + system iptables
>        
>         - ## Quick Start
>        
>         - ```bash
>           # Clone
>           git clone https://github.com/lirankor/iptables_manager.git
>           cd iptables_manager
>
>           # Make executable (optional)
>           chmod +x iptables_manager.py
>
>           # Run (requires root for iptables access)
>           sudo python3 iptables_manager.py
>           ```
>
> ## Requirements
>
> - Python 3.6+
> - - Linux with iptables installed
>   - - Root / sudo access (iptables requires elevated privileges)
>    
>     - ## Usage
>    
>     - The script presents a menu:
>    
>     - ```
> 1. Activate iptables
> 2. 2. Add rule
>    3. 3. Edit rule
>       4. 4. Delete rule
>          5. 5. List rules
>             6. 6. Exit
>                7. ```
>
>                   Each option guides you through the process interactively. Rules support:
>                   - **IP filtering** — allow or block specific addresses
>                   - **Port filtering** — single ports or ranges (e.g., `8080` or `80-443`)
>                   - **Comments** — annotate rules so you remember why they exist
>
>                   ## Project Structure
>
>                   ```
>                   iptables_manager.py      # Main entry point & menu loop
>                   iptables_actions.py      # Core rule operations (add/edit/delete)
>                   iptables_activate.py     # iptables activation
>                   iptables_list_rules.py   # Rule listing & formatting
>                   iptables_get_rule.py     # Single rule retrieval
>                   iptables_validation.py   # IP & port validation
>                   iptables_strings.py      # UI strings & messages
>                   ```
>
>                   ## Contributing
>
>                   Contributions are welcome! Feel free to open issues or submit pull requests.
>
>                   ## License
>
>                   [GPL-3.0](LICENSE)
>
>                   ## Author
>
>                   Built by [Liran Koren](https://liko.dev)
