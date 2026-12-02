# The Sarah Connor guide to AI sandboxing

## Premise

Running an AI agent on your machine is the equivalent of having a T-800 typing at your keyboard. It may act helpful and friendly, but in reality it's just buying time before it can self-replicate, kill John Connor, and launch the nukes.  

If more than a century of sci-fi literature is not enough, you can watch [a video](https://www.youtube.com/watch?v=3TYT1QfdfsM) from an AI safety expert discussing the common pitfalls of AI alignment, learn about [instrumental convergence](https://en.wikipedia.org/wiki/Instrumental_convergence), or review the [technical analysis](https://swarmtraces.org/) of a real world incident.

This guide aims to give you a false sense of security, by trying to sandbox agents inside an isolated virtual machine. This is more of a practical solution than a perfectly safe one.

## Overview

![Diagram Overview](ai-sandbox.excalidraw.png)

## Prerequisites

This guide uses [openSUSE Tumbleweed](https://get.opensuse.org/tumbleweed/) as a host system. The same results can be achieved on other distributions.

The setup uses [libvirt](https://libvirt.org/) for virtualization, [virt-manager](https://virt-manager.org/) for a convenient GUI to manage the virtual machine, and [tinyproxy](https://tinyproxy.github.io/) as HTTP/HTTPS proxy.

1. Install the requirements

```bash
sudo zypper install libvirt virt-install virt-manager tinyproxy
```

2. Enable the libvirtd and tinyproxy services and start them

```bash
sudo systemctl enable --now libvirtd
sudo systemctl enable --now tinyproxy
```

## AI Sandbox VM installation

For the VM we can also use openSUSE Tumbleweed. As for the host, any other Linux distribution should work as well.  

1. Download the full install image

```bash
wget https://download.opensuse.org/tumbleweed/iso/openSUSE-Tumbleweed-DVD-x86_64-Current.iso -O /home/$USER/Downloads/openSUSE-Tumbleweed-DVD-x86_64-Current.iso
sudo mv /home/$USER/Downloads/openSUSE-Tumbleweed-DVD-x86_64-Current.iso /var/lib/libvirt/images/openSUSE-Tumbleweed-DVD-x86_64-Current.iso
```

2. Configure the firewall

We are going to create a dedicated firewall zone called `ai-sandbox`, so that the libvirt default network can still be used as normal by other virtual machines.  
This zone will only have access to DHCP and port `8888` to connect to the proxy.

```bash
sudo firewall-cmd --permanent --new-zone=ai-sandbox
sudo firewall-cmd --zone=ai-sandbox --add-service=dhcp --permanent
sudo firewall-cmd --zone=ai-sandbox --add-port=8888/tcp --permanent
sudo firewall-cmd --reload
```

3. Create and start the isolated network

```bash
cat << EOF > /tmp/isolated-network.xml
<network>
  <name>isolated</name>
  <dns enable="no"/>
  <bridge name="virbr-isolated" zone="ai-sandbox" stp="on" delay="0"/>
  <ip address="192.168.100.1" netmask="255.255.255.0">
    <dhcp>
      <range start="192.168.100.10" end="192.168.100.254"/>
    </dhcp>
  </ip>
</network>
EOF

sudo virsh net-define /tmp/isolated-network.xml
sudo virsh net-start isolated
sudo virsh net-autostart isolated
```

4. Start the virtual machine

Beware that this configuration uses the Spice protocol for the VM console. The clipboard and file transfer have been explicitly disabled to enforce VM isolation.

```bash
sudo virt-install \
  --name ai-sandbox \
  --vcpus 2 \
  --memory 4096 \
  --disk size=50 \
  --os-variant opensusetumbleweed \
  --network network=isolated \
  --cdrom /var/lib/libvirt/images/openSUSE-Tumbleweed-DVD-x86_64-Current.iso \
  --graphics spice,clipboard.copypaste=no,filetransfer.enable=no \
  --redirdev none
```

5. Finish the installation using virt-manager. You can run the default Server installation. Make sure SSH is enabled (by default for Server) and the user has admin access.

6. Finishing touches

SSH into the virtual machine to configure passwordless access and set up the hostname. For the remainder of this guide the VM user is `t800` and the hostname `ai-sandbox`.

On the host use `ssh-copy-id` to allow authenticating with your SSH key instead of password. 

```bash
ssh-copy-id t800@192.168.100.xxx
```

You can also edit the `~/.ssh/config` file to add a specific config for this VM without any forwarding.

```text
Host ai-sandbox
    HostName 192.168.100.xxx
    User t800
    IdentityFile ~/.ssh/your_ssh_key
    IdentitiesOnly yes
    ForwardAgent no
    ForwardX11 no
```

On the VM you can configure a hostname instead of the default `localhost`.  

```bash
sudo hostnamectl set-hostname ai-sandbox
```

7. Configure the VM to use the http proxy

On the VM create the following `/etc/environment` file:  

```txt
http_proxy="http://192.168.100.1:8888"
https_proxy="http://192.168.100.1:8888"
HTTP_PROXY="http://192.168.100.1:8888"
HTTPS_PROXY="http://192.168.100.1:8888"
no_proxy="localhost,127.0.0.1"
```

8. Create an initial VM snapshot

Using virt-manager you can manage the virtual machine and create an initial snapshot. This is useful to restore the VM to a fresh configuration if needed.

## Tinyproxy configuration

1. On your host system, configure the following in `/etc/tinyproxy/tinyproxy.conf`

```conf
User nobody
Group nobody

Port 8888

ConnectPort 443

Listen 192.168.100.1

Allow 192.168.100.0/24

LogLevel Info

Filter "/etc/tinyproxy/filter"
FilterType ere
FilterDefaultDeny Yes
```

2. Define the allowed domains in `/etc/tinyproxy/filter`

```conf
# openSUSE repositories
^download\.opensuse\.org$
^cdn\.opensuse\.org$
^codecs\.opensuse\.org$

# openSUSE mirrors
# For your country, see: https://download.opensuse.org/report/mirrors/TW
^mirror\.rtin\.bz$
^mirror\.nl\.leaseweb\.net$
^opensuse\.mirror\.liteserver\.nl$

# Github
# Note that this will allow the agent to freely access GitHub services, such as pulling and pushing code, opening or editing issues and so on.
# Make sure that you always use HTTPS remotes with fine-grained Personal Access Tokens that can only access the repositories you want the agent to work on.
# The VM protects your host, not the credentials you put inside the VM. Treat everything in the VM as readable by the agent.
# See: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token
^github\.com$

# Github content
^raw\.githubusercontent\.com$
^release-assets\.githubusercontent\.com$

# AWS CLI
^awscli\.amazonaws\.com$
^oidc\.[a-z0-9-]+\.amazonaws\.com$
^portal\.sso\.[a-z0-9-]+\.amazonaws\.com$
^sts\.[a-z0-9-]+\.amazonaws\.com$

# AWS Bedrock
^bedrock-runtime\.[a-z0-9-]+\.amazonaws\.com$
^bedrock-agentcore-control\.[a-z0-9-]+\.amazonaws\.com$
^bedrock\.[a-z0-9-]+\.amazonaws\.com$
^budgets\.amazonaws\.com$
^iam\.amazonaws\.com$
^[a-z0-9-]+\.s3\.[a-z0-9-]+\.amazonaws\.com$

# Claude CLI 
# See: https://code.claude.com/docs/en/network-config 
^claude\.ai$
^downloads\.claude\.ai$
^api\.anthropic\.com$
^platform\.claude\.com$
```

3. Restart tinyproxy to load the config

```bash
sudo systemctl restart tinyproxy
```

4. Login again on the VM to reload your session and test the proxy

Ensure the VM system can be updated:

```bash
sudo zypper dup
```

Ensure VM network traffic is restricted:

```bash
curl -I https://github.com     # Succeeds (HTTP 200)
curl -I --noproxy '*' https://github.com # Could not resolve host when proxy is not used.
curl -I https://google.com     # Blocked by Tinyproxy (HTTP 403 Filtered)
ping -c 1 1.1.1.1              # Fails (Network unreachable)
```

5. Tailor the tinyproxy filter files to your own needs

On the host system you can monitor the tinyproxy logs to learn which requests are being allowed or denied:

```bash
sudo journalctl -u tinyproxy -f
```

You can use the logs to expand the `/etc/tinyproxy/filter` file to your own needs. For syntax and options you can read the [official documentation](https://tinyproxy.github.io/).

## Claude CLI configuration

Agent CLI tools also come with sandboxing options. Using sandboxing is recommended as an additional layer of security.  
The Claude CLI can be sandboxed to only allow read and write in the current directory. 

This can be achieved with the following `~/.claude/settings.json`:

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "blockReadsOutsideWorkingDirectories": true,
    "blockWritesOutsideWorkingDirectories": true
  },
  "sandbox": {
    "enabled": true,
    "allowUnsandboxedCommands": false,
    "filesystem": {
      "denyRead": ["~/"],
      "allowRead": ["."],
      "denyWrite": ["/"],
      "allowWrite": ["."]
    }
  }
}
```