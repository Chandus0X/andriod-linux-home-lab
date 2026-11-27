# Android Linux Home Lab

## Project Overview

This project uses a Samsung Galaxy A54 5G as a lightweight Linux-style home lab through Termux.

The phone hosts a Python web server and supports remote administration from a Windows laptop over a local Wi-Fi network.

## Lab Environment

- Device: Samsung Galaxy A54 5G
- Operating environment: Android with Termux
- Client: Windows laptop
- Network: Local Wi-Fi
- Web server: Python HTTP server
- Remote access: OpenSSH
- File transfer: SCP

## What I Practiced

- Linux command-line navigation and file management
- Installing packages in Termux
- Creating a basic HTML webpage
- Running a Python web server
- Accessing a service over a local network
- Configuring SSH remote access
- Transferring files securely using SCP
- Troubleshooting command-line errors

## Commands Used

Update packages:

    pkg update && pkg upgrade

Install tools:

    pkg install openssh python git

Start the web server:

    python -m http.server 8080

Start SSH:

    sshd

## Project Status

The basic web server, SSH access, and SCP file transfer have been tested successfully on the local network.

## Future Improvements

- Add screenshots of the working lab
- Document SSH configuration
- Explore file sharing and Linux services
- Improve project documentation
