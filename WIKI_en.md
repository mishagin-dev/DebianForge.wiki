# 📖 DebianForge Wiki

Complete documentation, guides, and tutorials for DebianForge project.

> **🇷🇺 Русская версия**: [WIKI_ru.md](WIKI_ru.md)

## 📋 Table of Contents

- [🏗️ Architecture](#️-architecture)
- [📋 Module Overview](#-module-overview)
- [🔧 Configuration](#-configuration)
- [📊 Reporting](#-reporting)
- [🛠️ Development](#️-development)
- [📚 Advanced Topics](#-advanced-topics)
- [🤝 Contributing](#-contributing)

---

## 🏗️ Architecture

The project uses a **Functional Grouping** architecture for better organization and maintainability:

```
DebianForge/
├── lib/                    # Core library functions
│   ├── config.sh          # Configuration management
│   ├── core.sh            # Core utilities
│   ├── packages.sh        # Package management
│   └── reports.sh         # Report generation
├── modules/                # Functional modules
│   ├── performance/        # Performance optimization
│   │   ├── benchmarks.sh   # System benchmarking
│   │   ├── kernel.sh       # Kernel tuning
│   │   ├── limits.sh       # System limits
│   │   ├── monitoring.sh   # Performance monitoring
│   │   ├── swap.sh         # Memory management
│   │   └── sysctl.sh       # Kernel parameters
│   ├── security/           # Security tools and auditing
│   │   ├── analyzer.sh     # Security analysis
│   │   ├── audit.sh        # Security auditing
│   │   ├── firewall.sh     # Firewall management
│   │   ├── integrity.sh    # System integrity
│   │   ├── logs.sh         # Log analysis
│   │   ├── network.sh      # Network security
│   │   ├── processes.sh    # Process monitoring
│   │   ├── reporter.sh     # Security reporting
│   │   ├── security.sh     # Security hardening
│   │   ├── ssh.sh          # SSH configuration
│   │   └── tools.sh        # Security utilities
│   └── system/             # System administration
│       ├── base-deps.sh    # Base dependencies
│       ├── packages.sh     # Package management
│       ├── timezone.sh     # Timezone configuration
│       └── update.sh       # System updates
├── resources/              # Configuration files and resources
│   ├── config/             # Configuration files
│   ├── limits.d/           # System limits
│   ├── modules/            # Module configurations
│   └── sysctl.d/           # Kernel parameters
└── reports/                # Generated reports and templates
    ├── performance/        # Performance reports
    ├── security/           # Security reports
    └── system/             # System reports
```

### Design Principles

- **Modularity**: Each module is self-contained and can be used independently
- **Configuration Management**: Centralized configuration with environment-specific overrides
- **Error Handling**: Comprehensive error management and logging
- **Security**: All operations go through main.sh for access control

---

## 📋 Module Overview

### Performance Module

The Performance module optimizes system performance through various tuning mechanisms:

#### Benchmarks (`benchmarks.sh`)
- **CPU Benchmarking**: Multi-core performance testing
- **Memory Benchmarking**: RAM and cache performance
- **Disk Benchmarking**: I/O performance measurement
- **Network Benchmarking**: Network throughput testing

#### Kernel Tuning (`kernel.sh`)
- **Parameter Optimization**: Automatic kernel parameter tuning
- **Performance Profiles**: Pre-configured optimization profiles
- **Custom Tuning**: User-defined parameter adjustments

#### Memory Management (`swap.sh`)
- **Swap Optimization**: Intelligent swap file management
- **RAM Tuning**: Memory allocation optimization
- **Cache Management**: Buffer and cache tuning

#### Network Optimization (`sysctl.sh`)
- **TCP/IP Tuning**: Network stack optimization
- **BBR Implementation**: Bottleneck Bandwidth and RTT
- **Connection Management**: Connection pool optimization

### Security Module

The Security module provides comprehensive security auditing and hardening:

#### Security Audit (`audit.sh`)
- **Vulnerability Assessment**: Automated security scanning
- **Configuration Review**: Security setting validation
- **Compliance Checking**: Security standard compliance
- **Risk Assessment**: Security risk evaluation

#### Firewall Management (`firewall.sh`)
- **UFW Configuration**: Uncomplicated Firewall setup
- **Rule Management**: Firewall rule optimization
- **Service Protection**: Service-specific firewall rules
- **Network Segmentation**: Network isolation rules

#### SSH Hardening (`ssh.sh`)
- **Configuration Security**: Secure SSH server settings
- **Key Management**: SSH key authentication
- **Access Control**: User and IP restrictions
- **Logging**: Comprehensive SSH activity logging

#### Intrusion Detection (`tools.sh`)
- **Fail2ban Setup**: Automated intrusion prevention
- **RKHunter Configuration**: Rootkit detection
- **Log Monitoring**: Security event monitoring
- **Alert System**: Security incident notifications

### System Module

The System module handles core system administration tasks:

#### Package Management (`packages.sh`)
- **System Updates**: Automated package updates
- **Dependency Management**: Package dependency resolution
- **Repository Management**: Package source configuration
- **Cleanup**: Package cache and orphan cleanup

#### Base Dependencies (`base-deps.sh`)
- **Essential Packages**: Core system package installation
- **Development Tools**: Development environment setup
- **Monitoring Tools**: System monitoring utilities
- **Security Tools**: Security-related packages

---

## 🔧 Configuration

### Main Configuration

The main configuration file is located at `resources/config/settings.conf`:

```bash
# Main configuration file
nano resources/config/settings.conf

# Key configuration sections:
# - System settings
# - Performance profiles
# - Security policies
# - Reporting options
# - Logging configuration
```

### Package Configurations

Individual package configurations are stored in `resources/config/packages/`:

```bash
# Security tool configurations
nano resources/config/packages/auditd.conf
nano resources/config/packages/clamav.conf
nano resources/config/packages/fail2ban.conf
nano resources/config/packages/rkhunter.conf

# System configurations
nano resources/config/packages/locales.conf
nano resources/config/packages/tmux.conf
nano resources/config/packages/unattended-upgrades.conf
```

### System Limits

System resource limits are configured in `resources/limits.d/`:

```bash
# System-wide limits
nano resources/limits.d/90-system-limits.conf
nano resources/limits.d/91-user-limits.conf
nano resources/limits.d/99-systemd-limits.conf

# Kernel parameters
nano resources/sysctl.d/10-fs.conf
nano resources/sysctl.d/20-net-core.conf
nano resources/sysctl.d/30-tcp.conf
nano resources/sysctl.d/40-icmp.conf
nano resources/sysctl.d/50-udp.conf
nano resources/sysctl.d/60-vm.conf
nano resources/sysctl.d/70-security.conf
nano resources/sysctl.d/80-ipv6-disable.conf
nano resources/sysctl.d/90-bbr.conf
nano resources/sysctl.d/95-kernel.conf
```

### Environment-Specific Configuration

Create environment-specific configurations:

```bash
# Development environment
cp resources/config/settings.conf resources/config/settings.dev.conf

# Production environment
cp resources/config/settings.conf resources/config/settings.prod.conf

# Staging environment
cp resources/config/settings.conf resources/config/settings.staging.conf
```

---

## 📊 Reporting

### Report Generation

Generate comprehensive reports through the centralized interface:

```bash
# Security audit reports
sudo ./main.sh report generate security full markdown
sudo ./main.sh report generate security quick html
sudo ./main.sh report generate security full json

# Performance benchmark reports
sudo ./main.sh report generate performance cpu markdown
sudo ./main.sh report generate performance full html
sudo ./main.sh report generate performance memory csv

# System health reports
sudo ./main.sh report generate system health html
sudo ./main.sh report generate system packages markdown
sudo ./main.sh report generate system updates json

# Comprehensive reports
sudo ./main.sh report generate comprehensive full html
sudo ./main.sh report generate comprehensive quick markdown
```

### Report Export

Export existing reports in different formats:

```bash
# Export security reports
sudo ./main.sh report export security html
sudo ./main.sh report export security csv
sudo ./main.sh report export security json

# Export performance reports
sudo ./main.sh report export performance html
sudo ./main.sh report export performance csv
sudo ./main.sh report export performance markdown

# Export system reports
sudo ./main.sh report export system health html
sudo ./main.sh report export system packages csv
```

### Report Management

Manage and organize generated reports:

```bash
# List available reports
sudo ./main.sh report list

# Show report details
sudo ./main.sh report show security latest
sudo ./main.sh report show performance cpu latest
sudo ./main.sh report show system health latest

# Clean old reports
sudo ./main.sh report clean --older-than 30d
sudo ./main.sh report clean --keep-latest 10
```

### Supported Formats

Reports are generated in multiple formats for different use cases:

#### HTML Reports
- **Interactive Interface**: Clickable navigation and filtering
- **Professional Styling**: Clean, modern design
- **Charts and Graphs**: Visual data representation
- **Export Options**: Download in various formats

#### JSON Reports
- **API Integration**: Machine-readable format
- **Data Processing**: Easy to parse and analyze
- **Automation**: Script-friendly output
- **Structured Data**: Hierarchical information organization

#### CSV Reports
- **Spreadsheet Import**: Excel and Google Sheets compatibility
- **Data Analysis**: Statistical analysis tools
- **Database Import**: Database system compatibility
- **Custom Processing**: Easy to manipulate with scripts

#### Markdown Reports
- **Documentation**: Version control friendly
- **GitHub Integration**: Native GitHub rendering
- **Easy Editing**: Simple text-based format
- **Portable**: Platform-independent format

#### Console Reports
- **Terminal Output**: Direct command line display
- **Logging**: Easy to capture and redirect
- **Scripting**: Pipeline-friendly output
- **Real-time**: Immediate feedback

---

## 🛠️ Development

### Project Structure

The project follows a modular design pattern:

```bash
# Core library functions
lib/
├── config.sh      # Configuration management
├── core.sh        # Core utilities and helpers
├── packages.sh    # Package management functions
└── reports.sh     # Report generation utilities

# Functional modules
modules/
├── performance/   # Performance optimization
├── security/      # Security tools and auditing
└── system/        # System administration

# Resources and configurations
resources/
├── config/        # Configuration files
├── limits.d/      # System limits
├── modules/       # Module configurations
└── sysctl.d/      # Kernel parameters
```

### Development Workflow

1. **Feature Development**:
   ```bash
   git checkout -b feature/new-feature
   # Implement feature
   git add .
   git commit -m "feat: add new feature"
   git push origin feature/new-feature
   ```

2. **Testing**:
   ```bash
   # Run tests
   ./scripts/test.sh
   
   # Manual testing
   sudo ./main.sh [module] [action] [options]
   ```

3. **Code Review**:
   - Create pull request
   - Address review comments
   - Ensure all tests pass

4. **Integration**:
   - Merge to develop branch
   - Run integration tests
   - Deploy to staging

### Coding Standards

#### Bash Scripting
- **Shebang**: Always use `#!/bin/bash`
- **Error Handling**: Use `set -euo pipefail`
- **Functions**: Prefix with module name (e.g., `security_audit`)
- **Variables**: Use descriptive names and quote all variables

#### Error Handling
```bash
#!/bin/bash
set -euo pipefail

# Function error handling
security_audit() {
    local exit_code=0
    
    if ! check_prerequisites; then
        echo "Error: Prerequisites not met" >&2
        return 1
    fi
    
    if ! run_audit; then
        echo "Error: Audit failed" >&2
        exit_code=1
    fi
    
    return $exit_code
}
```

#### Documentation
- **Header Comments**: Describe purpose and usage
- **Function Comments**: Explain parameters and return values
- **Inline Comments**: Clarify complex logic
- **Examples**: Include usage examples

#### Testing
- **Unit Tests**: Test individual functions
- **Integration Tests**: Test module interactions
- **End-to-End Tests**: Test complete workflows
- **Performance Tests**: Measure performance impact

### Module Development

#### Creating New Modules

1. **Module Structure**:
   ```bash
   modules/newmodule/
   ├── newmodule.sh        # Main module script
   ├── functions.sh         # Module functions
   ├── config.sh           # Module configuration
   └── tests/              # Module tests
   ```

2. **Module Registration**:
   ```bash
   # In main.sh
   source "modules/newmodule/newmodule.sh"
   ```

3. **Command Integration**:
   ```bash
   # In main.sh
   case "$1" in
       newmodule)
           shift
           newmodule_main "$@"
           ;;
   esac
   ```

#### Module Interface

Each module should implement:

```bash
# Main entry point
newmodule_main() {
    case "$1" in
        help)
            newmodule_help
            ;;
        action1)
            newmodule_action1 "$@"
            ;;
        action2)
            newmodule_action2 "$@"
            ;;
        *)
            echo "Unknown action: $1"
            newmodule_help
            exit 1
            ;;
    esac
}

# Help function
newmodule_help() {
    cat << EOF
Usage: $0 newmodule <action> [options]

Actions:
    action1    Description of action1
    action2    Description of action2
    help       Show this help message

Examples:
    $0 newmodule action1
    $0 newmodule action2 --option value
EOF
}
```

---

## 📚 Advanced Topics

### Performance Tuning

#### Kernel Parameter Optimization

```bash
# CPU optimization
echo 'performance' | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Memory optimization
echo 1 | sudo tee /proc/sys/vm/drop_caches
echo 0 | sudo tee /proc/sys/vm/swappiness

# Network optimization
echo 'net.core.rmem_max = 134217728' | sudo tee -a /etc/sysctl.conf
echo 'net.core.wmem_max = 134217728' | sudo tee -a /etc/sysctl.conf
```

#### System Limits Configuration

```bash
# User limits
echo '* soft nofile 65536' | sudo tee -a /etc/security/limits.conf
echo '* hard nofile 65536' | sudo tee -a /etc/security/limits.conf

# System limits
echo 'fs.file-max = 2097152' | sudo tee -a /etc/sysctl.conf
echo 'vm.max_map_count = 262144' | sudo tee -a /etc/sysctl.conf
```

### Security Hardening

#### SSH Configuration

```bash
# Secure SSH configuration
sudo tee /etc/ssh/sshd_config.d/security.conf << EOF
Protocol 2
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers username
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
EOF
```

#### Firewall Rules

```bash
# UFW configuration
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

### Monitoring and Alerting

#### System Monitoring

```bash
# Resource monitoring
watch -n 1 'free -h && df -h && uptime'

# Process monitoring
ps aux --sort=-%cpu | head -10
ps aux --sort=-%mem | head -10

# Network monitoring
ss -tuln
netstat -i
```

#### Log Analysis

```bash
# Security log analysis
sudo journalctl -u ssh -f
sudo tail -f /var/log/auth.log
sudo tail -f /var/log/fail2ban.log

# System log analysis
sudo journalctl -f
sudo tail -f /var/log/syslog
```

---

## 🤝 Contributing

### Getting Started

1. **Fork the Repository**:
   - Visit [DebianForge GitHub](https://github.com/mishagin-dev/DebianForge)
   - Click "Fork" to create your copy

2. **Clone Your Fork**:
   ```bash
   git clone https://github.com/yourusername/DebianForge.git
   cd DebianForge
   ```

3. **Set Up Remote**:
   ```bash
   git remote add upstream https://github.com/mishagin-dev/DebianForge.git
   git fetch upstream
   ```

### Development Process

1. **Create Feature Branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes**:
   - Implement your feature
   - Add tests
   - Update documentation

3. **Commit Changes**:
   ```bash
   git add .
   git commit -m "feat: add your feature description"
   ```

4. **Push and Pull Request**:
   ```bash
   git push origin feature/your-feature-name
   # Create pull request on GitHub
   ```

### Contribution Guidelines

#### Code Quality
- **Follow Standards**: Adhere to existing coding standards
- **Add Tests**: Include tests for new functionality
- **Update Docs**: Keep documentation current
- **Error Handling**: Implement proper error handling

#### Commit Messages
Use conventional commit format:
```bash
feat: add new security scanning feature
fix: resolve memory leak in performance module
docs: update configuration documentation
style: format code according to standards
refactor: restructure security audit logic
test: add unit tests for new functions
chore: update dependencies
```

#### Pull Request Process
1. **Description**: Clear description of changes
2. **Testing**: Evidence of testing
3. **Documentation**: Updated documentation
4. **Review**: Address review comments

### Testing

#### Running Tests
```bash
# Run all tests
./scripts/test.sh

# Run specific test suites
./scripts/test.sh unit
./scripts/test.sh integration
./scripts/test.sh performance
```

#### Writing Tests
```bash
#!/bin/bash
# tests/unit/test_function.sh

source "../../lib/core.sh"

test_function_name() {
    local result
    result=$(function_name "input")
    
    if [ "$result" = "expected_output" ]; then
        echo "PASS: function_name test"
        return 0
    else
        echo "FAIL: function_name test - expected 'expected_output', got '$result'"
        return 1
    fi
}

# Run test
test_function_name
```

### Documentation

#### Code Documentation
- **Function Headers**: Describe purpose, parameters, return values
- **Inline Comments**: Explain complex logic
- **Examples**: Include usage examples
- **Error Cases**: Document error conditions

#### User Documentation
- **Installation Guide**: Step-by-step setup
- **Configuration Guide**: Configuration options
- **Usage Examples**: Common use cases
- **Troubleshooting**: Common issues and solutions

---

## 📞 Support and Community

### Getting Help

- **GitHub Issues**: [Report bugs and request features](https://github.com/mishagin-dev/DebianForge/issues)
- **GitHub Discussions**: [Ask questions and share ideas](https://github.com/mishagin-dev/DebianForge/discussions)
- **Documentation**: Check this wiki and README files
- **Code Examples**: Look at existing implementations

### Community Guidelines

- **Be Respectful**: Treat others with respect
- **Help Others**: Share knowledge and experience
- **Follow Rules**: Adhere to project guidelines
- **Give Credit**: Acknowledge contributions

### Recognition

Contributors are recognized in:
- **Contributors List**: GitHub contributors page
- **Release Notes**: Acknowledgment in releases
- **Documentation**: Credit in relevant sections
- **Community**: Recognition in discussions

---

**Made with ❤️ for the Debian community**

*For Russian documentation, see [WIKI_ru.md](WIKI_ru.md)*
