# Setup LW-Autopilot with Backups 

We take Hetzner Storage Box as an example.

Install lw-autopilot if not done yet:

```bash
wget -qO- https://gitlab.jf-vogelbacher.de/jean/libre-workspace-autopilot/-/raw/main/install.sh | sudo bash
```

```bash
sudo -i 
USER=uxx
HOSTNAME=uxx.your-storagebox.de 
PORT=23 
REPO_NAME=borg-server1

apt update
apt install borgbackup pwgen -y 
ssh-keygen
ssh-copy-id -i .ssh/id_ed25519 -p $PORT -s $USER@$HOSTNAME
```

```bash
REPO_PW=$(pwgen 32 1) 
export BORG_PASSPHRASE=$REPO_PW 
borg init --encryption=repokey-blake2 ssh://$USER@$HOSTNAME:$PORT/./$REPO_NAME
BORG_KEY=$(borg key export ssh://$USER@$HOSTNAME:$PORT/./$REPO_NAME)
echo "$REPO_PW" > /etc/libre-workspace-autopilot/backup-passphrase
chmod 600 /etc/libre-workspace-autopilot/backup-passphrase
lw-autopilot config set backup.repository ssh://$USER@$HOSTNAME:$PORT/./$REPO_NAME 
lw-autopilot config set backup.passphrase_file /etc/libre-workspace-autopilot/backup-passphrase
echo "=================================================="
echo "Save the following output in your password manager"
echo "=================================================="
echo "Repository: ssh://$USER@$HOSTNAME:$PORT/./$REPO_NAME"
echo "Passphrase: $REPO_PW"
echo "Borg key:"
echo "$BORG_KEY"
echo "=================================================="
```

Thats it! Run the first backup manually, if you want:

```bash
lw-autopilot backup run
```

## Restore:

```bash
sudo -i

USER=uxx
HOSTNAME=uxx.your-storagebox.de 
PORT=23 
REPO_NAME=borg-server1

export BORG_REPO=ssh://$USER@$HOSTNAME:$PORT/./$REPO_NAME
export BORG_PASSCOMMAND="cat /etc/libre-workspace-autopilot/backup-passphrase"
borg list
mkdir /root/restore && cd /root/restore
# Replace ARCHIVE_NAME with an archive name from "borg list"
borg extract ::ARCHIVE_NAME etc/hostname
```
