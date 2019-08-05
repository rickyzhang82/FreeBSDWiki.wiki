# Download FreeBSD VM image

See [link](https://www.freebsd.org/where.html)

# Add an extra disk as home mount

```bash
gpart create -s GPT ada1
gpart add -t freebsd-ufs -a 1M ada1
newfs -U /dev/ada1p1
mkdir /home
add the following to /etc/fstab: 

/dev/ada1p1	/home	ufs	rw	2	2

mount /home
```

# Run ‘adduser’ to add Ricky account. 
Remember to add it to wheel group

# Enable sshd
Add line in /etc/rc.conf: `sshd_enable="YES"`

Run: `service sshd start`

# Add ssh key
`ssh-keygen -t rsa`

Copy ssh key from gtx host:
```
[Ricky@gtx .ssh]$ scp authorized_keys bsd:.ssh
Password for Ricky@freebsd:
authorized_keys                                                                                                                                                                                      100%   15KB  15.8MB/s   00:00    
[Ricky@gtx .ssh]$ scp config bsd:.ssh
config
```

# Change user login shell
`chsh -s /usr/local/bin/bash`

# Install pkg

## Install sudo pkg

`pkg install sudo`

Modify /usr/local/etc/sudoers 

```bash
## Same thing without a password
%wheel ALL=(ALL) NOPASSWD: ALL
```

## Install other useful pkg

```bash
[Ricky@freebsd ~/script]$ cat install-stuffs.sh 
pkg install -y vim-console
pkg install -y pkg
pkg install -y git
pkg install -y poudriere-devel
pkg install -y mkfile
pkg install -y rsync
pkg install -y nginx
pkg install -y unbound
pkg install -y screen
pkg install -y the_silver_searcher
pkg install -y htop
pkg install -y tmux
pkg install -y qemu-user-static
pkg install -y subversion
```

# Get FreeBSD port

```
sudo portsnap auto
```

# Build one port

## Clone pfsense and FreeBSD-ports from Github

https://github.com/pfsense/FreeBSD-ports

https://github.com/pfsense/pfsense

## Build Barnyard2 from FreeBSD official port

```bash
cd /usr/ports/security/barnyard2
make
```

## Build Barnyard2 from pfsense port

```bash
cd /home/Ricky/repo/github/pfsense/FreeBSD-ports/security/barnyard2
make
```
This will build Barnyard2 and its dependencies. But you need to answer so many settings dialog.

