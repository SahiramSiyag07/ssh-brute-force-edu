# SSH Cracker - Educational Project (Beginner-Friendly Guide)

This is an educational project for understanding SSH security vulnerabilities and brute-force techniques. **For authorized penetration testing and learning purposes only.**

---

## Table of Contents
1. [What is SSH Brute-Forcing?](#what-is-ssh-brute-forcing)
2. [What's Included](#whats-included)
3. [Prerequisites](#prerequisites)
4. [Installation Guide](#installation-guide)
5. [Creating Password Lists](#creating-password-lists)
6. [How to Use the Basic Version](#how-to-use-the-basic-version)
7. [How to Use the Advanced Version](#how-to-use-the-advanced-version)
8. [Understanding the Results](#understanding-the-results)
9. [Troubleshooting Common Issues](#troubleshooting-common-issues)
10. [Important Warnings](#important-warnings)

---

## What is SSH Brute-Forcing?

SSH brute-forcing is a technique where an attacker tries many username-password combinations to guess the correct credentials for an SSH server. It's like trying many different keys to unlock a door.

**Why learn about this?**
- To understand security vulnerabilities
- To test if your own servers are secure
- To learn about authentication mechanisms
- To understand how to protect against such attacks

---

## What's Included

This project has two Python scripts:

1. **ssh_brute.py** (Basic Version)
   - Best for beginners
   - Tests one username with many passwords
   - Simple and easy to understand

2. **advance_ssh_brute.py** (Advanced Version)
   - For more advanced users
   - Can test multiple usernames and passwords
   - Uses multiple threads (faster testing)
   - Can generate passwords automatically

---

## Prerequisites

Before you begin, you need:

1. **Python 3.6 or higher** - Check by running: `python --version`
2. **paramiko library** - This is the library we use to connect to SSH servers
3. **A target SSH server** - For learning, you can set up your own local SSH server

---

## Installation Guide

### Step 1: Check Python Installation

Open your terminal/command prompt and type:
```
python --version
```

You should see something like "Python 3.11.4" or similar. If you get an error, you need to install Python first.

### Step 2: Install the Required Library

Navigate to the project folder and run:
```
pip install -r requirements.txt
```

This will install the `paramiko` library which is needed for SSH connections.

---

## Creating Password Lists

### What is a Password List?

A password list is a text file where each line contains one password. The scripts will try each password one by one.

### Example Password List (passwords.txt):
```
password
123456
admin
letmein
qwerty
root
```

### How to Create Your Own:
1. Create a new text file
2. Add one password per line
3. Save it with a .txt extension

**Tip:** You can find many password lists online (like rockyou.txt) for learning purposes.

---

## How to Use the Basic Version

### The Simple Command

```
python ssh_brute.py -h <SERVER_IP> -u <USERNAME> -p <PASSWORD_FILE>
```

### Let's Break It Down:

| Part | Meaning | Example |
|------|---------|---------|
| `-h` | Target server IP or hostname | `-h 192.168.1.100` |
| `-u` | Username to test | `-u admin` |
| `-p` | Password list file | `-p passwords.txt` |

### Complete Example:

Let's say you want to test the username "admin" on a server at 192.168.1.100 using a password list called "passwords.txt":

```
python ssh_brute.py -h 192.168.1.100 -u admin -p passwords.txt
```

### What Will Happen?

1. The script will load all passwords from your file
2. It will try each password one by one
3. If a password works, it will save the credentials
4. If none work, it will tell you no credentials were found

### Optional Settings:

| Option | What It Does | Default |
|--------|--------------|---------|
| `-P` | SSH port number | 22 |
| `-t` | How long to wait before giving up (seconds) | 10 |
| `-r` | How many times to retry if something fails | 3 |
| `-d` | How long to wait between retries (seconds) | 5 |

Example with custom settings:
```
python ssh_brute.py -h 192.168.1.100 -u admin -p passwords.txt -t 30 -r 5
```

---

## How to Use the Advanced Version

### Basic Command

```
python advance_ssh_brute.py -h <SERVER_IP> -U <USERNAME_FILE> -P <PASSWORD_FILE>
```

### Complete Examples:

**Example 1: Test multiple usernames with a password list**
```
python advance_ssh_brute.py -h 192.168.1.100 -U users.txt -P passwords.txt
```

**Example 2: Single username with password list**
```
python advance_ssh_brute.py -h 192.168.1.100 -u admin -P passwords.txt
```

**Example 3: Generate passwords automatically**
```
python advance_ssh_brute.py -h 192.168.1.100 -U users.txt -g -l 8 -c lower,digit
```

**Example 4: Use more threads for faster testing**
```
python advance_ssh_brute.py -h 192.168.1.100 -U users.txt -P passwords.txt --threads 20
```

### Password Generation Options:

| Option | What It Does | Example |
|--------|--------------|---------|
| `-g` | Generate passwords instead of using a file | `-g` |
| `-l` | Length of generated passwords | `-l 8` |
| `-c` | Characters to use: lower (a-z), upper (A-Z), digit (0-9), special (!@#$) | `-c lower,digit` |

---

## Understanding the Results

### What Does the Output Mean?

**Success:**
```
[+] SUCCESS! Found valid credentials!
[+] Host: 192.168.1.100:22
[+] Username: admin
[+] Password: password123
```

**Failure:**
```
[-] Attack completed. No valid credentials found.
```

### Where Are Results Saved?

Successful credentials are saved to a file called `found_credentials.txt` in this format:
```
[2024-01-15 10:30:45] Host: 192.168.1.100:22 | User: admin | Pass: password123
```

---

## Troubleshooting Common Issues

### Issue 1: "paramiko module not found"
**Solution:** Run `pip install -r requirements.txt`

### Issue 2: "Connection refused"
**Possible causes:**
- SSH server is not running on the target
- Wrong IP address
- Firewall is blocking the connection

### Issue 3: "Connection timeout"
**Solutions:**
- Check if the server is reachable (ping it)
- Increase the timeout with `-t` option
- The server might be blocking your requests

### Issue 4: "No valid credentials found"
**This is actually good news!** It means:
- Either you need a better password list
- Or the server is well-protected

### Issue 5: Script runs very slowly
**Solutions:**
- Use the advanced version with more threads
- Decrease timeout value
- Check your internet connection

---

## Important Warnings

### ⚠️ LEGAL WARNING

**This tool is for educational purposes ONLY.**

- Only use on systems you own
- Only use on systems you have permission to test
- Unauthorized access is illegal and can result in legal consequences
- Always get written permission before testing any system

### ⚠️ ETHICAL USAGE

- Use this knowledge to improve security, not to break it
- Report any vulnerabilities you find responsibly
- Help others learn about security in a safe way

---

## Learning Exercises

Try these exercises to practice:

1. **Set up a local SSH server** and practice on your own machine
2. **Create different password lists** and see how long each takes
3. **Experiment with different thread counts** and see the difference in speed
4. **Try the password generation feature** and observe the patterns

---

## What's Next?

Now that you understand the basics, you can:

- Learn about other penetration testing tools
- Study network security in more depth
- Explore ethical hacking certifications
- Practice on legal hacking platforms like HackTheBox

---

## Credits

This project is for educational purposes and helps students understand:
- SSH authentication mechanisms
- Brute-force attack methodologies
- Python programming for security
- Multi-threading concepts
- Network security fundamentals

---

**Remember: With great power comes great responsibility! Use your knowledge wisely!**
