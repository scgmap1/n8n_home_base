# Quick Setup Guide - N8N + Ngrok on google VM

Complete setup guide for deploying N8N workflow automation on google cloud VM.

---

## Prerequisites

- Google Cloud Platform account with billing enabled
- ngrok for static address for web hooks

---

## Step 1: Google Cloud VM Setup

### 1.1 Access Google Cloud Console
1. Navigate to [Google Cloud Console](https://console.cloud.google.com/)
2. Sign in with your Google account
3. Select or create a project for this deployment

### 1.2 Create VM Instance

1. **Navigate to Compute Engine:**
   - Go to `Navigation Menu (☰)` → `Compute Engine` → `VM instances`
   - Click `CREATE INSTANCE` button

2. **Configure Basic Settings:**
   - **Name:** `n8n-production` (or your preferred name)
   - **Region:** Choose closest to your location (e.g., `us-central1`)
   - **Zone:** Select any available zone (e.g., `us-central1-a`)

3. **Machine Configuration:**
   - **Series:** E2
   - **Machine type:** `e2-medium` (2 vCPU, 4 GB memory)
   - Note: This is minimum recommended; upgrade to `e2-standard-2` for better performance

4. **Boot Disk Configuration:**
   - Click `CHANGE` button under Boot disk
   - **Operating System:** Ubuntu
   - **Version:** Ubuntu 22.04 LTS
   - **Boot disk type:** Balanced persistent disk
   - **Size:** 20 GB (minimum), 30 GB recommended
   - Click `SELECT`

5. **Firewall Configuration:**
   - ✅ Check `Allow HTTP traffic`
   - ✅ Check `Allow HTTPS traffic`

6. **Advanced Options (Expand):**
   - Go to `Networking` → `Network interfaces` → `default`
   - Under `External IPv4 address` → Click dropdown → Select `CREATE IP ADDRESS`
   - **Name:** `n8n-static-ip`
   - **Type:** Static
   - Click `RESERVE`
   - Click `DONE`

7. Click `CREATE` button at the bottom

### 1.3 Configure Firewall Rules

After VM is created, set up additional firewall rules:

1. **Navigate to Firewall:**
   - Go to `VPC Network` → `Firewall` → `CREATE FIREWALL RULE`

2. **Create N8N Port Rule:**
   - **Name:** `allow-n8n-port`
   - **Direction:** Ingress
   - **Action on match:** Allow
   - **Targets:** All instances in the network (or Specified target tags: `n8n-server`)
   - **Source filter:** IPv4 ranges
   - **Source IPv4 ranges:** `0.0.0.0/0`
   - **Protocols and ports:** 
     - ✅ Specified protocols and ports
     - `tcp: 5678`
   - Click `CREATE`

### 1.4 Connect to VM via SSH

**Option A: Browser SSH (Easiest)**
1. Go back to `Compute Engine` → `VM instances`
2. Find your VM instance
3. Click `SSH` button in the Connect column
4. A new browser window will open with terminal access

**Option B: gcloud CLI (Recommended for advanced users)**
```bash
# Install gcloud CLI if not already installed
# Visit: https://cloud.google.com/sdk/docs/install

# Initialize and authenticate
gcloud init
gcloud auth login

# Connect to VM
gcloud compute ssh n8n-production --zone=us-central1-a
```

**Option C: Standard SSH with Keys**
1. Generate SSH key pair locally (if you don't have one):
```bash
ssh-keygen -t rsa -b 4096 -C "your-email@example.com"
```

2. Add SSH key to GCP:
   - Go to `Compute Engine` → `Metadata` → `SSH KEYS` tab
   - Click `ADD SSH KEY`
   - Paste your public key content
   - Click `SAVE`

3. Connect using SSH:
```bash
ssh -i ~/.ssh/id_rsa username@EXTERNAL_IP
```

### 1.5 Verify VM Setup

Once connected via SSH, verify the setup:

```bash
# Check system information
uname -a
cat /etc/os-release

# Check available disk space
df -h

# Check memory
free -h

# Check network connectivity
ping -c 3 google.com

# Check external IP
curl ifconfig.me
```

### 1.6 Document Your Configuration

**Save the following information securely:**
- VM External IP: `___________________`
- VM Internal IP: `___________________`
- VM Zone: `___________________`
- SSH Username: `___________________`
- Project ID: `___________________`

---

**✅ Step 1 Complete!** 

Your Google Cloud VM is now ready. The instance is running Ubuntu 22.04 LTS with proper network configuration and firewall rules for N8N.

**Next:** Proceed to Step 2 - Initial Server Configuration