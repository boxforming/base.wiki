## Controlling computers remotely

**macOS** and **Linux** usually using `ssh` to provide remote access.
There is plenty of terminal applications to use on controller machine under any OS.

Contrariwise, crossplatform tools to manage remote
**Windows** hosts is a quite rare kind. [Ansible](https://ansible.com) team
did magnificent work to bring Unix to Windows remoting
to working state. Unfortunately, we spend multiple days to
make installation usable.

Purpose of this guide is to prepare computer for remote access
as much painless as we can. Ideally, we should run one time
a few commands on operator computer to generate access keys and certificates
and grant access for them on client machines. All other
automation and management tasks should be done using remote access.

## Operator's computer

### TL;DR Windows

Launch Powershell with Administrative privileges, run command below and don't close window.

```powershell
iwr -useb https://raw.githubusercontent.com/boxforming/base/master/scripts/boxforming.psm1 | iex
New-ClientAuthCert -Username <target-user-name>
Start-CertShareServer -Username <target-user-name>
```

### TL;DR macOS/Linux

Launch your preferred terminal application and using bash shell launch:

macOS

```shell
source /dev/stdin <<< "$(curl -s https://raw.githubusercontent.com/boxforming/base/master/scripts/disksys.sh)"
```

Linux

```shell
source <(curl -s https://raw.githubusercontent.com/boxforming/base/master/scripts/boxforming.sh) 
new_client_auth_cert "username"
start_cert_share_server "username"
```

Window should stay open until the end of procedure.

Fast lane: [Configure target](#target-machine)

Detailed guide:

### Certificate generation

To access Windows host you can use at least
[5 different methods](https://docs.ansible.com/ansible/latest/user_guide/windows_winrm.html).
Password authentication is easiest,
but passwords will be stored as plain text on
controlling machine, which is simply unacceptable.
We ended up using certificate authentication. Other methods
have much more complicated setup and despite secure channels
and other benefits they mostly use plaintext passwords
at operator's side.

We need to create certificate for use on operator's computer
and then transfer it to the target machines.
**Please do not create certificate on target computer!**

Windows client authentication certificate will be bound to the user account
on target machine. To do so, we need to launch simple command
which will install certificate into computer's certificate store,
and will assign it to the user's account.

Additionally, ssh-compatible `key.pub` file also generated,
so you can also use the private key for ssh logins.


#### Using OpenSSL on Linux and Mac

Run this command from terminal. Certificate, Private and Public SSH keys will be generated automatically.

```shell
source <(curl -s https://raw.githubusercontent.com/boxforming/base/master/scripts/boxforming.sh) ; new_client_auth_cert "username"
```

#### Using PowerShell on Windows

Launch Powershell with Administrative privileges, run command below:

```powershell
New-ClientAuthCert -Username <target-user-name>
```

`New-ClientAuthCert` cmdlet allows you to create new self-signed certificate
for client authentication. `-Username` parameter defines which user
should be authenticated with this certificate and `-Path` parameter
defines file system prefix for generated certificate and private key.

### Install WSL (Windows only)

Use [this guide](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
from Microsoft.

### Install Ansible with winrm

Use [this guide](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#installing-the-control-node)
from Ansible.

After ansible successfully installed, install pywinrm
module to access Windows machines by installing

```shell
pip3 install pywinrm || pip install pywinrm
```

### Launch Web Server to access certificate

#### Windows:

```powershell
Start-CertShareServer -Username <target-user-name>
```

#### macOS or Linux (WIP)

```shell
python -m $(python -c 'import sys; print("http.server" if sys.version_info[:2] > (2,7) else "SimpleHTTPServer")')
```

## Target machine

### TL;DR Windows

Launch Powershell with Administrative privileges, run those commands:

```powershell
iwr -useb https://raw.githubusercontent.com/boxforming/base/master/scripts/boxforming.psm1 | iex
Enable-WinRM -Verbose
Import-ClientAuthCert -Url http://<control machine ip>:50580/cert.pem
Initialize-Insomnia
```

### TL;DR macOS/Linux (WIP, not works yet)

Launch Powershell with Administrative privileges, run those commands:

```shell
source <(curl -s https://raw.githubusercontent.com/boxforming/base/master/scripts/boxforming.sh) 
enable_sshd
import_client_auth_cert "username"
initialise_insomnia
```

### Setup WinRM

Launch `Install-WinRM` cmdlet in the `powershell` window.

```powershell
Enable-WinRM -Verbose
```

### Install certificate

To simplify bootstrap you can share your certificate using Web server.

Importing client auth certificate from http server:

```powershell
Import-ClientAuthCert -Url http://<control machine ip>:50580/cert.pem
```

Or use local file:

```powershell
Import-ClientAuthCert -File C:\Users\admin\cert.pem
```

After assignment you'll get message like this:

```
ansible_user=$Username
ansible_connection=winrm
ansible_winrm_cert_pem=crt.pem
ansible_winrm_cert_key_pem=key.pem
ansible_winrm_transport=certificate
ansible_winrm_server_cert_validation=ignore
```

This is a part of ansible inventory.