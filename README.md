# Secure Linux Mail Relay & Alerting Lab

A hands-on Linux system administration and email security lab built on **Ubuntu 24.04 LTS** (DigitalOcean), configured to send authenticated system alerts via **Postfix** and **Brevo SMTP Relay** using a custom domain (`secmail-lab.online`).

---

## Architecture Overview

```text
[ Ubuntu 24.04 Server ] ---> [ Postfix MTA ] ---> [ Brevo SMTP Relay (:2525) ] ---> [ Admin Inbox ]
                                   │
                    (Address Rewriting via generic)
                                   │
                       admin@secmail-lab.online

Operating System: Ubuntu 24.04 LTS (DigitalOcean Droplet)

Mail Transfer Agent (MTA): Postfix (configured as send-only / null client)

SMTP Relay Provider: Brevo (smtp-relay.brevo.com:2525)

Custom Domain: secmail-lab.online (Namecheap)

Key Configurations & Security
1. DNS & Email Authentication
To ensure high deliverability and prevent spoofing, the following DNS records were configured and verified:

SPF (Sender Policy Framework): Authorized Brevo servers to send emails on behalf of secmail-lab.online.

DKIM (DomainKeys Identified Mail): Cryptographic signing enabled for outgoing messages.

DMARC: Policy configured to monitor and protect domain reputation.

2. Postfix Relay & Address Rewriting
Configured SASL authentication (sasl_passwd) for secure connection to Brevo on port 2525.

Implemented smtp_generic_maps (/etc/postfix/generic) to rewrite local system addresses (root@mail.secmail-lab.online) into clean, valid sender addresses (admin@secmail-lab.online).

Verified outgoing delivery with custom display names (Server Admin <admin@secmail-lab.online>).

echo "Testing admin email address" | mail -s "Admin Test" -a "From: Server Admin <admin@secmail-lab.online>" <recipient@example.com>

Result: Successfully delivered to the primary inbox (bypassing spam filters) with verified SPF/DKIM/DMARC headers.

Future Roadmap
[ ] Add Bash scripts for automated disk/memory and SSH login alerts (cron).

[x] Implement server hardening with UFW firewall and Fail2Ban.

[ ] Expand local lab testing via WSL2 / Docker.

Verification & Testing
Outgoing mail delivery was tested via CLI (mailutils):


## 🛡️ Server Hardening (UFW & Fail2Ban)

To protect the public-facing Ubuntu 24.04 server from unauthorized access and brute-force attacks, host-based firewall rules and automated intrusion prevention were implemented.

### 1. Firewall Configuration (`UFW`)
Configured **Uncomplicated Firewall (UFW)** to deny all incoming traffic by default while explicitly allowing only required services (SSH, mail, and HTTP).

```bash
# Ensure SSH access is permitted before enabling the firewall
sudo ufw allow OpenSSH

# Set default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Enable the firewall
sudo ufw enable

# Verify status and active rules
sudo ufw status
