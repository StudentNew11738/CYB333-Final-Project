
# Python Automated Penetration Testing Toolkit

**Author:** Adil Pence  
**Course:** CYB 333 - Security Automation  
**University:** National University  
**Project:** Final Course Project

## Project Overview

The Python Automated Penetration Testing Toolkit is a command-line security automation tool designed to perform authorized network probing, SHA-256 hash comparison, and automated security logging.

The objective of this project is to demonstrate how Python can automate repetitive cybersecurity tasks while incorporating input validation, error handling, security restrictions, and accountability through logging.

## Project Features

- Automated TCP port scanning.
- Detection of open, closed, or filtered ports.
- Restrictions against unauthorized network targets.
- SHA-256 hash comparison using a sample wordlist.
- Hash format validation.
- Missing wordlist detection.
- Automated timestamped security logging.
- Command-line usage instructions.
- Error handling and meaningful status messages.

## Technologies Used

- Python 3
- GitHub
- GitHub Codespaces
- Visual Studio Code
- ChatGPT for development assistance and troubleshooting

## Requirements and Dependencies

The project was developed and tested using Python 3.14.2 in GitHub Codespaces.

The following Python standard libraries are used:

- os: File and operating system operations.
- sys: Command-line argument processing.
- socket: TCP network connections.
- hashlib: SHA-256 hash generation and comparison.
- logging: Automated security event recording.

No external Python packages or API keys are required.

## Installation and Setup

Clone the repository:

```bash
git clone https://github.com/StudentNew11738/CYB333-Final-Project.git
```

Navigate to the project directory:

```bash
cd CYB333-Final-Project
```

Verify Python is installed:

```bash
python --version
```

Display the toolkit usage instructions:

```bash
python pentest_toolkit.py
```

## Network Probing

The network probing function checks the following TCP ports:

| Port | Common Service |
|------|----------------|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 3389 | Remote Desktop Protocol |
| 445 | SMB |
| 8080 | Alternative HTTP |

Run an authorized local network scan:

```bash
python pentest_toolkit.py probe 127.0.0.1
```

The toolkit restricts network probing to localhost and 127.0.0.1 to prevent unauthorized external scanning.

## Open Port Testing

To demonstrate open port detection, start a local HTTP server in a separate terminal:

```bash
python -m http.server 8080 --bind 127.0.0.1
```

Run the network probe again from another terminal:

```bash
python pentest_toolkit.py probe 127.0.0.1
```

The expected result is that port 8080 is reported as open.

Stop the HTTP server using Ctrl+C after testing.

Keep the forwarded port private when using GitHub Codespaces.

## SHA-256 Hash Comparison

The hash comparison function demonstrates how SHA-256 hashes can be compared against entries in an educational wordlist.

The included wordlist.txt contains synthetic test values and does not contain actual user credentials.

Generate a sample SHA-256 hash:

```bash
python -c "import hashlib; print(hashlib.sha256('CYB333LabTest'.encode()).hexdigest())"
```

Run the hash comparison function using the generated hash:

```bash
python pentest_toolkit.py crack <hash> wordlist.txt
```

Replace <hash> with the generated SHA-256 value.

The toolkit reports whether a matching hash was found without displaying the matching plaintext value.

## Security Logging

The toolkit automatically creates the following log file:

```text
pentest_operations.log
```

The log records security events, including:

- Toolkit initialization.
- Network probing activity.
- Open port detection.
- Unauthorized target rejection.
- Successful and unsuccessful hash comparisons.
- Invalid hash formats.
- Missing wordlist errors.

View the security log:

```bash
cat pentest_operations.log
```

The logging system uses timestamps and INFO, WARNING, and ERROR severity levels.

## Security Controls

Several security controls were incorporated into the project:

- Localhost-only network probing.
- SHA-256 hash format validation.
- Wordlist file verification.
- Network connection timeouts.
- Exception handling.
- Protection against plaintext credential exposure in logs.
- Use of synthetic test data.
- Exclusion of generated logs and Python cache files from version control.

These controls demonstrate the importance of incorporating security into automation during development rather than treating it as an afterthought.

## Testing and Validation

The following functional tests were successfully completed in GitHub Codespaces:

| Test | Result |
|------|--------|
| Python syntax validation | PASS |
| Command-line usage instructions | PASS |
| Closed or filtered port detection | PASS |
| Open port 8080 detection | PASS |
| Unauthorized target rejection | PASS |
| Successful hash comparison | PASS |
| Unsuccessful hash comparison | PASS |
| Invalid SHA-256 hash rejection | PASS |
| Missing wordlist error handling | PASS |
| Automated security logging | PASS |
| Timestamped event recording | PASS |

Testing included both successful operations and expected failure conditions to evaluate the reliability of the toolkit.

These functional tests do not represent a comprehensive security audit.

## Project File Structure

```text
CYB333-Final-Project/
    pentest_toolkit.py
    wordlist.txt
    README.md
    .gitignore
```

The security log and Python cache files are generated locally during execution.

## Artificial Intelligence Assistance

ChatGPT was used during project development to assist with:

- Python code development and explanations.
- Security control implementation.
- Troubleshooting and debugging.
- Developing functional test cases.
- Reviewing security logging.
- Preparing technical documentation.

AI-generated recommendations were evaluated through hands-on testing in GitHub Codespaces.

## Project Limitations

- Network probing is restricted to the local environment.
- Only predefined TCP ports are scanned.
- Hash comparison supports SHA-256.
- Hash comparison is limited to entries in the supplied wordlist.
- The toolkit uses a command-line interface.
- The toolkit is an educational demonstration rather than an enterprise vulnerability assessment platform.

## Future Improvements

Potential future enhancements include:

- Configurable port selection.
- Automated unit testing.
- Structured JSON or CSV reporting.
- Security dashboard integration.
- Improved command-line argument processing.
- Additional authorized lab environments.
- Integration with security information and event management systems.

## Ethical Use

This toolkit was developed for educational purposes as part of the CYB 333 Security Automation course at National University.

It is intended exclusively for authorized security testing in controlled environments. Users must obtain appropriate authorization before performing security assessments on systems they do not own.

## Conclusion

This project demonstrates how Python can automate network security assessments, hash comparison, and security event logging. It also emphasizes the importance of input validation, responsible testing, error handling, and documentation when developing cybersecurity automation tools.
