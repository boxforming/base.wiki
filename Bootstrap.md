## Control Windows remotely

Accessing and remoting for Windows hosts is a quite
complicated task. [Ansible](https://ansible.com) team
did magnificent work to bring Unix to Windows remoting
to working state. Unfortunately, we spend multiple days to
make installation usable.


## Operator's computer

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
Please do not create certificate on target computer!

Client authentication certificate will be bound to the user account
on target machine. To do so, we need to launch simple command
which will install certificate into computer's certificate store,
and will assign it to the user's account.



#### Using OpenSSL on Linux and Mac

Run this command from terminal. Certificate will be generated automatically.

TODO

```shell
source <(curl -s https://raw.githubusercontent.com/boxforming/base/master/scripts/boxforming.sh) ; new_client_auth_cert "username"
```

#### Using PowerShell on Windows

Launch Powershell with Administrative privileges, run command below:

```
iwr -useb http://apla.me/boxforming.ps1 | iex ; New-ClientAuthCert -Username <target-user-name>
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

```
pip3 install pywinrm || pip install pywinrm
```

### WIP: Launch Web Server to access certificate

```
python -m $(python -c 'import sys; print("http.server" if sys.version_info[:2] > (2,7) else "SimpleHTTPServer")')
```

## Target machine

Launch Powershell with Administrative privileges, run command below and don't close window.

```
iwr -useb http://apla.me/boxforming.ps1 | iex
```

### Setup WinRM

Launch `Install-WinRM` cmdlet in the `powershell` window.

```
Install-WinRM -Verbose
```

### Install certificate

To simplify bootstrap you can share your certificate using Web server.

In this case, first download certificate with

```
Download-Cert -Url http://site.com/cert.pem -File cert.pem
```

Replace `site.com`  with actual site url.

Binding certificate to the current user account:

```
Assign-Cert -File C:\Users\admin\cert.pem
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