# Hands-On Lab: Local AWS EC2 Simulation (LocalStack + Docker Amazon Linux 2 + User Data + SSH / PuTTY)

## Overview & Objectives
This lab documents a complete, locally executed simulation of an AWS EC2 deployment workflow without incurring cloud costs. Throughout this exercise, the following infrastructure and access workflows were provisioned, validated, and cleaned up:
1. **API Infrastructure Provisioning:** Created an EC2 Key Pair, Security Group, and Instance registration via the LocalStack AWS API (`awslocal`).
2. **Compute & Bootstrap Automation:** Deployed a real Amazon Linux 2 Docker container executing a custom `user-data.sh` bootstrap script to install and start an Apache HTTP server (`httpd`).
3. **Dual-Client SSH Access & Verification:** Validated passwordless SSH authentication using both Windows OpenSSH (`.pem`) and PuTTY (`.ppk`), followed by complete environment teardown.

## Environment & Prerequisites
- **Host OS:** Windows 11 with PowerShell 5.1
- **Container Engine:** Docker Desktop running locally
- **Cloud Emulator:** LocalStack running via Docker Compose (`http://127.0.0.1:4566`) with `awslocal` CLI configured
- **SSH Tooling:** Windows OpenSSH Client (`ssh`, `ssh-keygen`) and PuTTY / PuTTYgen

---

## Step 1: Workspace Initialization & Key Pair Generation

A clean local working directory was created and the `EC2Tutorial` RSA key pair was generated through LocalStack:

```powershell
# 1. Create and enter the lab working directory
mkdir C:\aws-labs\ec2-lab -Force
cd C:\aws-labs\ec2-lab

# 2. Generate the EC2 Key Pair in LocalStack and export the private key (.pem)
awslocal ec2 create-key-pair --key-name EC2Tutorial --query 'KeyMaterial' --output text | Out-File -Encoding ascii -FilePath EC2Tutorial.pem
```

### Troubleshooting: Private Key Permissions & Public Key Encoding
When extracting the public key with `ssh-keygen -y`, Windows OpenSSH rejected `EC2Tutorial.pem` due to inherited read permissions for `BUILTIN\Usuarios`:

```text
Bad permissions. Try removing permissions for user: BUILTIN\Usuarios (S-1-5-32-545) on file C:/aws-labs/ec2-lab/EC2Tutorial.pem.
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
Permissions for 'EC2Tutorial.pem' are too open.
Load key "EC2Tutorial.pem": bad permissions
```

Additionally, standard PowerShell redirection (`>`) defaults to UTF-16 LE with BOM, which causes Linux `sshd` to ignore `authorized_keys`.

**Resolution:** Permission inheritance was stripped from `EC2Tutorial.pem` (equivalent to `chmod 400`), and the `.pub` key was exported in clean ASCII encoding:

```powershell
# 1. Restrict private key read access exclusively to the current Windows user
icacls EC2Tutorial.pem /inheritance:r /grant:r "$($env:USERNAME):(R)"

# 2. Extract the public key (.pub) in clean ASCII without BOM
(ssh-keygen -y -f EC2Tutorial.pem) | Set-Content -Encoding Ascii -Path EC2Tutorial.pub
```

**Verification:** `ls EC2Tutorial.*` confirmed both `EC2Tutorial.pem` (1,704 bytes) and `EC2Tutorial.pub` (766 bytes) were valid and non-empty.

---

## Step 2: Security Group & EC2 Instance Registration in LocalStack

A Security Group (`launch-wizard-1`) was created with ingress rules allowing inbound TCP traffic on ports `22` (SSH) and `80` (HTTP). *(Note: Commands were executed sequentially to prevent Windows PowerShell 5.1 multiline paste reordering).*

```powershell
# 1. Create Security Group
$sgId = awslocal ec2 create-security-group --group-name launch-wizard-1 --description "Allow SSH and HTTP" --query 'GroupId' --output text

# 2. Authorize inbound SSH (Port 22)
awslocal ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 22 --cidr 0.0.0.0/0

# 3. Authorize inbound HTTP (Port 80)
awslocal ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 80 --cidr 0.0.0.0/0
```

**Execution Output:**
```json
{
    "Return": true,
    "SecurityGroupRules": [
        {
            "SecurityGroupRuleId": "sgr-a4dbbecbc8a142772",
            "GroupId": "sg-efeee42156dc4d446",
            "IsEgress": false,
            "IpProtocol": "tcp",
            "FromPort": 22,
            "ToPort": 22,
            "CidrIpv4": "0.0.0.0/0",
            "SecurityGroupRuleArn": "arn:aws:ec2:us-east-1:000000000000:security-group-rule/sgr-a4dbbecbc8a142772"
        }
    ]
}
{
    "Return": true,
    "SecurityGroupRules": [
        {
            "SecurityGroupRuleId": "sgr-9a298779ac44308dd",
            "GroupId": "sg-efeee42156dc4d446",
            "IsEgress": false,
            "IpProtocol": "tcp",
            "FromPort": 80,
            "ToPort": 80,
            "CidrIpv4": "0.0.0.0/0",
            "SecurityGroupRuleArn": "arn:aws:ec2:us-east-1:000000000000:security-group-rule/sgr-9a298779ac44308dd"
        }
    ]
}
```

Next, `user-data.sh` was written with Unix line endings (**LF**) including the `hostname` package (omitted in the minimal `amazonlinux:2` base image) and `/usr/sbin/httpd` invoked directly without `systemd`. The EC2 instance was then registered in LocalStack:

```powershell
# 4. Generate user-data.sh with Unix LF line endings
[System.IO.File]::WriteAllText("$PWD\user-data.sh", "#!/bin/bash`nyum update -y`nyum install -y httpd hostname`necho `"<h1>Hello World from `$(hostname -f)</h1>`" > /var/www/html/index.html`n/usr/sbin/httpd`n")

# 5. Register the EC2 instance in LocalStack
$instanceId = awslocal ec2 run-instances --image-id ami-0c55b159cbfafe1f0 --instance-type t2.micro --key-name EC2Tutorial --security-group-ids $sgId --user-data file://user-data.sh --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=MyFirstInstance}]' --query 'Instances[0].InstanceId' --output text

# 6. Verify instance state and assigned IP metadata
awslocal ec2 describe-instances --instance-ids $instanceId --query 'Reservations[0].Instances[0].{ID:InstanceId,State:State.Name,PublicIP:PublicIpAddress,PrivateIP:PrivateIpAddress}' --output table
```

**Execution Output:**
```text
----------------------------------------------------------------------
|                          DescribeInstances                         |
+---------------------+-----------------+-----------------+----------+
|         ID          |    PrivateIP    |    PublicIP     |  State   |
+---------------------+-----------------+-----------------+----------+
|  i-e6832f56312ebbf3e|  10.187.76.154  |  54.214.114.96  |  running |
+---------------------+-----------------+-----------------+----------+
```

---

## Step 3: Deploying the Amazon Linux 2 Compute Container

An `amazonlinux:2` container was launched with host port mappings `2222 -> 22` (SSH) and `8080 -> 80` (HTTP), provisioning `ec2-user` with passwordless `sudo`, injecting `EC2Tutorial.pub` into `authorized_keys`, executing `user-data.sh`, and starting the SSH daemon in the foreground:

```powershell
docker run -d --name sim-ec2-al2 -p 2222:22 -p 8080:80 `
  -v "${PWD}/EC2Tutorial.pub:/tmp/key.pub:ro" `
  -v "${PWD}/user-data.sh:/tmp/user-data.sh:ro" `
  amazonlinux:2 bash -c "
    yum install -y openssh-server sudo &&
    ssh-keygen -A &&
    useradd -m ec2-user &&
    echo 'ec2-user ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers &&
    mkdir -p /home/ec2-user/.ssh &&
    cat /tmp/key.pub > /home/ec2-user/.ssh/authorized_keys &&
    chown -R ec2-user:ec2-user /home/ec2-user/.ssh &&
    chmod 700 /home/ec2-user/.ssh &&
    chmod 600 /home/ec2-user/.ssh/authorized_keys &&
    bash /tmp/user-data.sh &&
    /usr/sbin/sshd -D
  "
```

**Verification:** After package installation completed, querying the exposed HTTP endpoint confirmed Apache was serving the dynamic hostname page generated by `user-data.sh`:

```powershell
PS C:\aws-labs\ec2-lab> curl.exe http://localhost:8080
<h1>Hello World from 4b51adbab87f</h1>
```

---

## Step 4: SSH Connection & Validation via PowerShell (`.pem`)

Connecting via OpenSSH using IPv4 (`-4` / `127.0.0.1`) avoided IPv6 (`::1`) resolution delays on Windows `localhost`:

```powershell
ssh -4 -i EC2Tutorial.pem -p 2222 ec2-user@127.0.0.1
```

**Session Validation Output:**
```text
[ec2-user@4b51adbab87f ~]$ whoami
ec2-user
[ec2-user@4b51adbab87f ~]$ sudo yum list installed | grep httpd
generic-logos-httpd.noarch             18.0.0-4.amzn2                @amzn2-core
httpd.x86_64                           2.4.71-1.amzn2.0.1            @amzn2-core
httpd-filesystem.noarch                2.4.71-1.amzn2.0.1            @amzn2-core
httpd-tools.x86_64                     2.4.71-1.amzn2.0.1            @amzn2-core
[ec2-user@4b51adbab87f ~]$ exit
logout
Connection to localhost closed.
```

### Troubleshooting: Host Key Verification Failure on Container Recreation
Recreating `sim-ec2-al2` regenerates the container's SSH host keys via `ssh-keygen -A`, triggering a `REMOTE HOST IDENTIFICATION HAS CHANGED!` warning in Windows OpenSSH.

**Resolution:** Remove stale host entries from `known_hosts` before reconnecting:
```powershell
ssh-keygen -R "[localhost]:2222"
ssh-keygen -R "[127.0.0.1]:2222"
```

---

## Step 5: Key Conversion (`.ppk`) & SSH Access via PuTTY

To validate legacy Windows SSH workflows, the private key was converted and tested in PuTTY:

1. **Key Conversion (`PuTTYgen`):**
   - Loaded `C:\aws-labs\ec2-lab\EC2Tutorial.pem` using the **All Files (*.*)** filter.
   - Exported the converted private key as `C:\aws-labs\ec2-lab\EC2Tutorial.ppk`.
2. **Session Configuration (`PuTTY`):**
   - Configured **Host Name:** `ec2-user@127.0.0.1`, **Port:** `2222`, **Connection type:** `SSH`.
   - Attached `EC2Tutorial.ppk` under **Connection > SSH > Auth** (*Private key file for authentication*).
   - Saved the profile as `LocalStack-EC2` and established the session.

**Verification:** Authenticated automatically as `ec2-user` using `imported-openssh-key` without a password prompt, confirming `whoami` and `httpd` package status inside the PuTTY terminal:

![PuTTY SSH Session Verification](C:\aws-labs\ec2-lab/putty_connection_success.png)

---

## Step 6: Lab Environment Teardown

Upon completing verification, the Docker container and simulated AWS resources in LocalStack were destroyed:

```powershell
# 1. Remove the Amazon Linux 2 Docker container
docker rm -f sim-ec2-al2

# 2. Terminate and delete LocalStack EC2 resources
awslocal ec2 terminate-instances --instance-ids $instanceId
awslocal ec2 delete-security-group --group-id $sgId
awslocal ec2 delete-key-pair --key-name EC2Tutorial
```

**Teardown Output:**
```text
PS C:\aws-labs\ec2-lab> docker rm -f sim-ec2-al2
sim-ec2-al2

PS C:\aws-labs\ec2-lab> awslocal ec2 terminate-instances --instance-ids $instanceId
{
    "TerminatingInstances": [
        {
            "InstanceId": "i-e6832f56312ebbf3e",
            "CurrentState": {
                "Code": 32,
                "Name": "shutting-down"
            },
            "PreviousState": {
                "Code": 16,
                "Name": "running"
            }
        }
    ]
}

PS C:\aws-labs\ec2-lab> awslocal ec2 delete-security-group --group-id $sgId
{
    "Return": true,
    "GroupId": "sg-efeee42156dc4d446"
}

PS C:\aws-labs\ec2-lab> awslocal ec2 delete-key-pair --key-name EC2Tutorial
{
    "Return": true,
    "KeyPairId": "key-dd6802369ec475582"
}
```