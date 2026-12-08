# jellyfin-on-Arch-Linux

## Install Jellyfin on Arch Linux

**1. Install the packages**

Jellyfin is in the official repos (`extra`), split into three packages.

```bash
sudo pacman -Syu jellyfin-server jellyfin-web jellyfin-ffmpeg
```

To install `jellyfin-bin` from the AUR instead, see the Alternatives section at the end, then continue from step 2.

**2. Enable and start the service**

```bash
sudo systemctl enable --now jellyfin.service
systemctl status jellyfin
```

**3. Give Jellyfin access to your media**

The service runs as the `jellyfin` user, so it needs read access to your media. All three options below give it that access. They differ in where the files live and how access is granted.

- **Option A: ACLs on your existing folder.** You leave your files where they are and add a permission rule for the `jellyfin` user on that folder. Nothing moves and no new groups are needed. It's the quickest option, but it works only on Linux filesystems (ext4, btrfs, xfs), and if the files are in your home directory you also have to open up traversal on `/home/youruser`.
- **Option B: shared media folder with group access.** You create a dedicated folder (`/srv/media`) and a `media` group, add both `jellyfin` and yourself to it, and move your files in. It takes more setup, but it's the cleanest long-term arrangement. Your home directory stays locked down, and new files inherit the group automatically because of the setgid bit. It also works well if several users or services (Sonarr, Radarr, torrent clients) need to write to the same library.
- **Option C: separate drive (NTFS, exFAT, FAT32).** This is for media on an external or secondary drive formatted with a Windows-style filesystem. Those filesystems don't support Linux permissions, so `setfacl`, `chown`, and `chmod` do nothing. Instead, you set the owner and group for the whole drive in `/etc/fstab`, and the permissions are applied every time it mounts.

Which to pick:

| Your situation | Option |
|---|---|
| Media is on a Linux filesystem and you want the fastest fix | A |
| You want a clean, long-term setup or multiple apps sharing the library | B |
| Media is on an NTFS, exFAT, or FAT32 drive | C |

If your media is on a Linux-formatted drive that's mounted separately (for example ext4 at `/mnt/media`), use A or B, not C.

**Option A: ACLs on your existing folder**

```bash
sudo setfacl -R -m u:jellyfin:rx /path/to/media
```

If your files are under `/home/youruser/...`, `jellyfin` also needs execute (traverse) permission on each parent directory:

```bash
sudo setfacl -m u:jellyfin:x /home/youruser
```

**Option B: shared media folder with group access**

Use `/srv/media` (or `/mnt/media` on the same disk as your system).

Create the folder and a media group:

```bash
sudo mkdir -p /srv/media
sudo groupadd media
```

Add Jellyfin and your own user to the group:

```bash
sudo usermod -aG media jellyfin
sudo usermod -aG media youruser
```

Log out and back in so your user picks up the new group.

Set ownership and permissions:

```bash
sudo chown -R youruser:media /srv/media
sudo find /srv/media -type d -exec chmod 2775 {} +
sudo find /srv/media -type f -exec chmod 664 {} +
```

- `2775` on directories gives the group read/write/traverse access, and the leading `2` (setgid) makes new files inherit the `media` group.
- `664` on files lets the group read them.

Move your media in, then restart Jellyfin so it picks up the new group:

```bash
sudo mv /path/to/old/media/* /srv/media/
sudo systemctl restart jellyfin
```

**Option C: separate drive (NTFS, exFAT, FAT32)**

`chown` and `chmod` don't work on these filesystems. Ownership is set at mount time in `/etc/fstab` instead.

Find the drive's UUID and filesystem type:

```bash
lsblk -f
```

Note the `UUID` and `FSTYPE` of your media partition (for example `exfat`, `ntfs`, or `vfat`).

Create the media group and add users (skip if you already did this in Option B):

```bash
sudo groupadd media
sudo usermod -aG media jellyfin
sudo usermod -aG media youruser
```

Get your user ID and the media group ID:

```bash
id -u youruser
getent group media
```

The first command prints your UID (usually `1000`). The second prints a line like `media:x:970:jellyfin,youruser`, where `970` is the GID.

Create the mount point:

```bash
sudo mkdir -p /mnt/media
```

Add the entry to `/etc/fstab`:

```bash
sudo nano /etc/fstab
```

Add one line, matching your filesystem. Replace the UUID, `1000`, and `970` with your values.

```
# exFAT
UUID=XXXX-XXXX  /mnt/media  exfat  uid=1000,gid=970,umask=002,nofail  0  0

# FAT32
UUID=XXXX-XXXX  /mnt/media  vfat   uid=1000,gid=970,umask=002,nofail  0  0

# NTFS (in-kernel ntfs3 driver)
UUID=XXXXXXXXXXXXXXXX  /mnt/media  ntfs3  uid=1000,gid=970,umask=002,nofail  0  0
```

- `uid` and `gid` set the owner and group of every file on the drive.
- `umask=002` gives owner and group read/write/traverse, and others read-only.
- `nofail` stops a missing drive from blocking boot.

Mount and test:

```bash
sudo systemctl daemon-reload
sudo mount -a
```

If `mount -a` prints an error, fix the line in `/etc/fstab` before rebooting.

Verify the ownership:

```bash
ls -ld /mnt/media
findmnt /mnt/media
```

`ls` should show your user and the `media` group.

Restart Jellyfin:

```bash
sudo systemctl restart jellyfin
```

**4. Open the firewall (only if you use one)**

```bash
# ufw
sudo ufw allow 8096/tcp

# firewalld
sudo firewall-cmd --permanent --add-port=8096/tcp
sudo firewall-cmd --reload
```

Ports:
- `8096` is HTTP
- `8920` is HTTPS
- `1900/udp` and `7359/udp` are for DLNA and auto-discovery on the LAN

**5. Run the setup wizard**

Open `http://localhost:8096`, or `http://<server-ip>:8096` from another machine. Create your admin account and add your libraries using the path from step 3 (`/path/to/media` for Option A, `/srv/media` for Option B, `/mnt/media` for Option C).

**6. Enable hardware transcoding (optional)**

Add the service user to the render and video groups, then restart:

```bash
sudo usermod -aG render,video jellyfin
sudo systemctl restart jellyfin
```

Install the driver for your GPU:
- Intel: `intel-media-driver`
- AMD: `libva-mesa-driver`
- NVIDIA: `nvidia-utils`

In the dashboard, go to Playback > Transcoding and select VAAPI, QSV, or NVENC. Use `jellyfin-ffmpeg` (path `/usr/lib/jellyfin-ffmpeg/ffmpeg`) rather than the stock `ffmpeg` package.

## Useful paths

- Config: `/etc/jellyfin/`
- Data and database: `/var/lib/jellyfin/`
- Logs: `journalctl -u jellyfin -f`, or `/var/log/jellyfin/`

## Alternatives

**Alternative to step 1: install `jellyfin-bin` from the AUR**

`jellyfin-bin` is a prebuilt version, useful if you want a different release than the repo.

If you already installed the repo packages, remove them first to avoid conflicts:

```bash
sudo pacman -Rns jellyfin-server jellyfin-web jellyfin-ffmpeg
```

Option 1: with an AUR helper (`yay` or `paru`):

```bash
yay -S jellyfin-bin
```

Option 2: manually with `makepkg`:

```bash
sudo pacman -S --needed base-devel git
git clone https://aur.archlinux.org/jellyfin-bin.git
cd jellyfin-bin
makepkg -si
```

Check the `PKGBUILD` before building (`less PKGBUILD`), since AUR packages are user-submitted.

Then enable and start the service as in step 2:

```bash
sudo systemctl enable --now jellyfin.service
```

Continue with steps 3 to 6 as normal.

## Common snags

Permission errors and blank libraries are the most common problems. Both usually trace back to step 3, so check that the `jellyfin` user can read every folder in the path.
