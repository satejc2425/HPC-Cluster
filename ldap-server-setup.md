# LDAP explained and installation steps (param.com lab)

Satej Rajendra Chougule

## What is LDAP?

LDAP (Lightweight Directory Access Protocol) keeps user accounts in one central place. Every computer in the lab checks usernames and passwords against it, so you don’t create the same user on each machine.

| Term | Meaning | In this lab |
| --- | --- | --- |
| slapd | The OpenLDAP server program | Runs on ldap.param.com |
| dc | Domain component, the root of the tree | dc=param,dc=com |
| ou | Organisational unit, like a folder | ou=People, ou=group |
| uid / cn | Name of a user / group | uid=cjames, cn=students |
| DN | Full address of an entry | uid=cjames,ou=People,dc=param,dc=com |
| LAM | Web page for managing LDAP | http://ldap.param.com/lam/ |
| SSSD | Lets a client machine log in using LDAP | Installed on clients |

Ports: 389 for LDAP and STARTTLS, 636 for LDAPS, 80 for LAM.

## How the directory is organised

LDAP stores entries in a tree. You read a DN (distinguished name) from the entry up to the root.

```
dc=param,dc=com
├── ou=People
│   └── uid=rkumar
└── ou=group
    ├── cn=students
    └── cn=teachers
```

Each entry has an **objectClass**, which decides what attributes it can hold. A Linux user needs `posixAccount` (UID, home directory, shell). A Linux group needs `posixGroup` (GID, members).

**How to use this guide:** do the steps in order, and don’t move on until the check for that step works.

## Steps 1 to 7: installation

| Item | Value |
| --- | --- |
| LDAP server | ldap.param.com, 192.168.100.30, interface ens33 |
| DNS server | 192.168.100.128 |
| Base DN | dc=param,dc=com |
| Admin DN | cn=admin,dc=param,dc=com |

### Step 1: static IP and DNS record

**Why:** clients find the server by name and address, so neither must change.

Run `ip a` to confirm your interface name. On the LDAP server, edit the existing file in `/etc/netplan/` so that ens33 has a fixed address. YAML needs spaces, not tabs.

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses: [192.168.100.30/24]
      nameservers:
        addresses: [192.168.100.128]
        search: [param.com]
```

```bash
sudo netplan apply
ip a show ens33
```

If this server reaches the internet only through ens33, also add a default route through your gateway under ens33.

On the DNS server, add this record to the param.com zone, increase the zone serial and restart BIND. With split-horizon DNS, put it in the internal zone file.

```
ldap    IN  A   192.168.100.30
```

```bash
sudo systemctl restart bind9
dig ldap.param.com @192.168.100.128 +short
```

The answer should be 192.168.100.30.

### Step 2: set the hostname (LDAP server)

**Why:** the TLS certificate in step 8 is issued for ldap.param.com, so the server must know itself by that name.

```bash
sudo hostnamectl set-hostname ldap.param.com
sudo sed -i 's/127.0.1.1.*/127.0.1.1 ldap.param.com ldap/' /etc/hosts
hostname -f
```

`hostname -f` should print ldap.param.com.

### Step 3: update and open the firewall

**Why:** the firewall blocks everything you don’t allow. Port 22 is SSH, 80 is the LAM web page, 389 is LDAP and 636 is LDAPS.

```bash
sudo apt update && sudo apt upgrade -y
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 389/tcp
sudo ufw allow 636/tcp
sudo ufw enable
sudo ufw status
```

Allow OpenSSH before enabling the firewall, or you can lose your SSH session.

### Step 4: install and configure OpenLDAP

**Why:** `slapd` is the server that stores the directory. `ldap-utils` gives you commands such as `ldapsearch` to talk to it. The domain param.com becomes the base DN dc=param,dc=com.

```bash
sudo apt install -y slapd ldap-utils
sudo dpkg-reconfigure slapd
```

| Wizard question | Answer |
| --- | --- |
| Omit OpenLDAP server configuration? | No |
| DNS domain name | param.com |
| Organisation name | Param |
| Administrator password | Your own strong password |
| Remove the database when slapd is purged? | No |
| Move old database? | Yes |

Check that the service runs and answers:

```bash
systemctl status slapd
ldapsearch -x -LLL -H ldap://localhost -b dc=param,dc=com dn
```

### Step 5: install LAM and access it

**Why:** LAM is a web front end. It doesn’t store users itself; it reads and writes entries in slapd.

**5.1 Install** (on the LDAP server):

```bash
sudo apt install -y ldap-account-manager
sudo systemctl status apache2
```

**5.2 Open the SSH tunnel.** The LDAP server is on a host-only network, so run this on your own computer (PowerShell on Windows), not on the server:

```bash
ssh -L 8080:192.168.100.30:80 satej@192.168.110.128
```

Enter the password for satej and keep the window open. Then browse to http://localhost:8080/lam/.

| Part | Meaning |
| --- | --- |
| -L | Forward a port on your computer to a remote address |
| 8080 | Port opened on your computer |
| 192.168.100.30:80 | Where traffic ends up: the LAM web server |
| satej@192.168.110.128 | Machine you log in to, which passes the traffic on |

The path is browser → localhost:8080 → encrypted SSH to 192.168.110.128 → plain HTTP to 192.168.100.30:80.

- **Port 8080 in use:** use `-L 8081:192.168.100.30:80` and open port 8081.
- **Channel open failed:** on 192.168.110.128, run `curl -I http://192.168.100.30/lam/`.
- **Administratively prohibited:** set `AllowTcpForwarding yes` in `/etc/ssh/sshd_config` on 192.168.110.128 and restart SSH.

**5.3 General settings.** On the login page click **LAM configuration**, then **Edit general settings**. Enter the master password (default `lam`), set a new one and save.

**5.4 Server profile.** Click **LAM configuration**, then **Edit server profiles**, and open profile `lam` (default password `lam`; change it). Field names can differ slightly between LAM versions.

| Tab | Setting | Value |
| --- | --- | --- |
| General settings | Server address | ldap://localhost:389 |
| General settings | Activate TLS | no (change in step 8) |
| General settings | Login method | Fixed list |
| General settings | List of valid users | cn=admin,dc=param,dc=com |
| General settings | Tree suffix | dc=param,dc=com |
| Account types | Users: LDAP suffix | ou=People,dc=param,dc=com |
| Account types | Groups: LDAP suffix | ou=group,dc=param,dc=com |
| Modules | Users | Personal, Unix, Shadow |
| Modules | Groups | Unix |
| Module settings | UID number range for users | 10000 to 30000 |
| Module settings | GID number range for groups | 10000 to 20000 |

Click **Save**.

**5.5 Log in.** Choose user admin and enter the LDAP admin password from step 4. If LAM offers to create missing suffixes, click **Create**.

### Step 6: create groups

**What you learn:** a group is an entry with a name (`cn`) and a number (`gidNumber`). Linux uses the number to check permissions.

Create groups first, because every Linux user needs a primary group. Open **Accounts**, then **Groups**, and click **New group**.

| Field | What to enter |
| --- | --- |
| Suffix | ou=group |
| RDN identifier | cn |
| Group name | students |
| GID number | Leave empty for automatic numbering |
| Description | All students |
| Group members | Leave empty for now |

Click **Save**. Repeat for `teachers` with the description All teachers.

### Step 7: create users

**What you learn:** a user’s primary group is stored on the user as `gidNumber`. Extra memberships are stored on the group as `memberUid`.

**7.1** Open **Accounts**, then **Users**, and click **New user**. Check that the suffix is People and the RDN identifier is uid.

**7.2 Personal tab**

| Field | What to enter (example) |
| --- | --- |
| First name | Ravi |
| Last name (required) | Kumar |
| Description | Student |

**7.3 Unix tab**

| Field | What to enter |
| --- | --- |
| User name | rkumar |
| Common name | Ravi Kumar |
| UID number | Leave empty |
| Gecos | Leave empty |
| Primary group | students |
| Additional groups | Optional, through **Edit groups** |
| Home directory | /home/rkumar |
| Login shell | /bin/bash |

**7.4 Shadow tab:** keep the defaults.

**7.5 Set the password.** Click **Set password**, type it twice, keep **Unix** ticked, leave **Force password change** unticked for lab testing and click **Ok**.

**7.6** Click **Save**, then **Back to user list**.

### Manage and check accounts

- **Add a user to another group:** edit the group, click **Edit members**, move the user to the selected side and save.
- **Delete a user:** tick the user, click **Delete selected users** and confirm.
- **Tree view:** open **Tools**, then **Tree view**, and click the small expander beside a folder.

Check from the server terminal:

```bash
ldapsearch -x -H ldap://localhost -D "cn=admin,dc=param,dc=com" -W -b "dc=param,dc=com" "(uid=rkumar)"
ldapsearch -x -H ldap://localhost -D "cn=admin,dc=param,dc=com" -W -b "ou=group,dc=param,dc=com" cn gidNumber memberUid
```

## Step 8: secure LDAP with TLS (on the server)

**Why:** without TLS, passwords cross the network as readable text. You make your own certificate authority (CA), use it to sign the server’s certificate, and tell clients to trust that CA. STARTTLS upgrades a connection on port 389; LDAPS is encrypted from the start on port 636.

**8.1 Create the certificates**

```bash
sudo mkdir -p /etc/ldap/tls && cd /etc/ldap/tls
sudo openssl genrsa -out ca.key 4096
sudo openssl req -x509 -new -key ca.key -sha256 -days 3650 -out ca.crt -subj "/C=IN/O=Param Lab/CN=Param Lab Root CA"
sudo openssl genrsa -out ldap.key 2048
sudo openssl req -new -key ldap.key -out ldap.csr -subj "/C=IN/O=Param Lab/CN=ldap.param.com"
echo "subjectAltName=DNS:ldap.param.com" | sudo tee ldap.ext
sudo openssl x509 -req -in ldap.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out ldap.crt -days 825 -sha256 -extfile ldap.ext
sudo chown openldap:openldap ldap.key
sudo chmod 600 ldap.key
```

The `chown` line is not in the manual. Without it, slapd cannot read its key.

**8.2 Tell slapd to use them**

```bash
cd ~
cat > tls.ldif <<'EOF'
dn: cn=config
changetype: modify
replace: olcTLSCACertificateFile
olcTLSCACertificateFile: /etc/ldap/tls/ca.crt
-
replace: olcTLSCertificateFile
olcTLSCertificateFile: /etc/ldap/tls/ldap.crt
-
replace: olcTLSCertificateKeyFile
olcTLSCertificateKeyFile: /etc/ldap/tls/ldap.key
EOF
sudo ldapmodify -Y EXTERNAL -H ldapi:/// -f tls.ldif
```

**8.3 Turn on port 636.** In `/etc/default/slapd`, set this line, then restart:

```
SLAPD_SERVICES="ldap:/// ldapi:/// ldaps:///"
```

```bash
sudo systemctl restart slapd
```

**8.4 Trust the CA and test.** In `/etc/ldap/ldap.conf`, set `TLS_CACERT /etc/ldap/tls/ca.crt`, then run:

```bash
sudo systemctl restart apache2
ldapsearch -x -ZZ -H ldap://ldap.param.com -b dc=param,dc=com dn
ldapsearch -x -H ldaps://ldap.param.com -b dc=param,dc=com dn
```

**8.5 LAM:** in the server profile, set the server address to `ldap://ldap.param.com` and Activate TLS to yes.

## Step 9: connect a client

**Why:** this is the point of LDAP. SSSD lets the client look up users on the server, so no local account is needed. `id cjames` shows the UID and groups coming from LDAP.

Run these on an Ubuntu client that uses your DNS server. First copy `/etc/ldap/tls/ca.crt` from the LDAP server to the client.

```bash
sudo apt install -y sssd libpam-sss libnss-sss
sudo cp ca.crt /etc/sssd/ca.crt
sudo tee /etc/sssd/sssd.conf >/dev/null <<'EOF'
[sssd]
services = nss, pam
domains = param.com

[domain/param.com]
id_provider = ldap
auth_provider = ldap
ldap_uri = ldaps://ldap.param.com
ldap_search_base = dc=param,dc=com
ldap_tls_cacert = /etc/sssd/ca.crt
cache_credentials = true
EOF
sudo chmod 600 /etc/sssd/sssd.conf
sudo pam-auth-update --enable mkhomedir
sudo systemctl enable sssd
sudo systemctl restart sssd
id cjames
su - cjames
```

The manual uses `authselect`, which is a Red Hat family tool. On Ubuntu use `pam-auth-update` as above. Its `ldap_user_home_directory = /home/%u` line is also left out, because that setting expects the name of an LDAP attribute, not a path.

## Step 10: back up (on the server)

**Why:** every account lives in this one database. `slapcat` writes it to an LDIF file, a plain-text form of the entries that you can open and read.

```bash
sudo slapcat -b dc=param,dc=com > ~/backup_$(date +%F).ldif
```

Practise restoring (manual section 10.2) only after taking a VM snapshot, because it deletes the database.

## Reference

Based on the OpenLDAP lab manual by Mr Dheeraj Madhukar, adapted to this lab.
