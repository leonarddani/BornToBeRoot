*This activity has been created as part of the 42 curriculum by ldani42.*

# Born2beRoot

## Description
Born2beRoot is a system administration project whose goal is to introduce the fundamentals of
Linux server setup and security. The project consists of installing and configuring a virtual
machine with a minimal Linux operating system while applying strict security rules.

The activity focuses on understanding how an operating system works at a low level, how to
secure remote access, manage users and permissions, enforce password policies, configure
firewalls, and automate system monitoring tasks.

---

## Instructions

### Requirements
- Oracle VirtualBox
- A Linux host system (or macOS / Windows with VirtualBox)
- Debian ISO image

### Installation & Setup
1. Create a new virtual machine in VirtualBox.
2. Install **Debian GNU/Linux** with minimal packages.
3. Configure disk partitioning using **LVM**.
4. Create a normal user (`ldani42`) and a custom group (`users42`).
5. Configure SSH to run on port **4242** with root login disabled.
6. Enable and configure the firewall (UFW).
7. Enforce password policies using PAM.
8. Configure sudo with logging and security restrictions.
9. Create a monitoring script and schedule it with cron.

### Execution
- The system runs continuously inside the virtual machine.
- A monitoring script (`monitoring.sh`) is executed every 10 minutes via cron and broadcasts
  system information using `wall`.

---

## Project Design Choices

### Operating System Choice: Debian
**Debian** was chosen for this project due to its stability, strong community support, and
extensive documentation. Debian is widely used in server environments and emphasizes reliability
over bleeding-edge features, which makes it ideal for a security-focused project.

**Pros:**
- Very stable and reliable
- Large package repository
- Excellent documentation
- Commonly used on servers

**Cons:**
- Older package versions compared to some distributions
- Less beginner-friendly than some desktop-oriented distros

---

### Partitioning
- Logical Volume Manager (LVM) was used to provide flexibility in disk management.
- LVM allows resizing and managing partitions dynamically, which is useful in server environments.

---

### Security Policies
- Root SSH login is disabled.
- SSH runs on a non-default port (4242).
- Firewall blocks all incoming traffic except SSH.
- Password complexity and expiration policies are enforced.
- Administrative privileges are granted through sudo only, with logging enabled.

---

### User Management
- A normal user `ldani42` was created.
- The user belongs to the `users42` group and the `sudo` group.
- All privileged actions are performed using `sudo`.

---

## Required Comparisons

### Debian vs Rocky Linux
| Debian | Rocky Linux |
|------|-------------|
| Community-driven | Enterprise-focused |
| Very stable | RHEL-compatible |
| Large package ecosystem | Strong enterprise support |
| Slower updates | More strict lifecycle |

Debian was preferred for its flexibility and community support, while Rocky Linux is more suited
for enterprise environments requiring RHEL compatibility.

---

### AppArmor vs SELinux
| AppArmor | SELinux |
|--------|---------|
| Profile-based | Label-based |
| Easier to configure | More complex but more granular |
| Debian default | RHEL/Rocky default |
| Less strict | Stronger mandatory access control |

AppArmor was chosen because it is simpler to manage and is the default security module on Debian.

---

### UFW vs firewalld
| UFW | firewalld |
|----|-----------|
| Simple and user-friendly | More complex |
| Rule-based | Zone-based |
| Ideal for small servers | Better for large infrastructures |

UFW was selected due to its simplicity and suitability for this project.

---

### VirtualBox vs UTM
| VirtualBox | UTM |
|-----------|-----|
| Cross-platform | macOS-focused |
| Widely used at 42 | Better Apple Silicon support |
| Mature ecosystem | Newer tool |

VirtualBox was chosen because it is the standard virtualization tool used in the 42 curriculum.

---

## Monitoring
A custom Bash script (`monitoring.sh`) displays:
- CPU and memory usage
- Disk usage
- System architecture
- Network information
- Active users
- Sudo command count

The script is executed every 10 minutes using cron and broadcasts output via `wall`.

---

## Resources
- Debian Documentation: https://www.debian.org/doc/
- Linux PAM Documentation
- OpenSSH Manual (`man ssh`, `man sshd`)
- UFW Documentation
- Cron Manual (`man crontab`)
- Bash Manual

### AI Usage Disclosure
AI was used as a learning and assistance tool to:
- Understand Linux concepts and security best practices
- Clarify system administration commands
- Help structure explanations and documentation
- Assist in writing and reviewing the monitoring script and README

All commands and configurations were manually reviewed, tested, and applied by the author.

---

## Conclusion
Born2beRoot provides a strong foundation in Linux system administration, emphasizing security,
best practices, and automation. The project simulates real-world server setup scenarios and
prepares students for further infrastructure and DevOps-related work.
