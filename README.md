# jellyfin-on-Arch-Linux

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

- **Option A: ACLs on your existing folder.** You leave your files where they are and add a permission rule for the `jellyfin` user on that folder. Nothing moves and no new groups are needed. It's the quickest option, but it works only on Linux filesystems (ext4, btrfs, xfs), and if the files are in your home directory you also have to allow traversal through your home directory.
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

Grant access to the media folder only, not your whole home directory. Replace `/home/youruser/Media` with the folder that holds your media.

```bash
sudo setfacl -m u:jellyfin:x /home/youruser
sudo setfacl -R -m u:jellyfin:rX /home/youruser/Media
sudo setfacl -R -d -m u:jellyfin:rX /home/youruser/Media
```

- The first line lets `jellyfin` pass through your home directory to reach the media folder, without letting it list or read anything else there. It gives execute only (`x`).
- The second line grants read access to the media folder and everything in it. The capital `X` sets execute only on directories, not on every file.
- The third line sets a default ACL, so files you add to that folder later are readable automatically.
- If your media is nested deeper (for example `/home/youruser/Videos/Media`), give `x` to each parent directory in the path as well.

Verify:

```bash
sudo -u jellyfin ls /home/youruser/Media
getfacl /home/youruser
```

`getfacl` should show `user:jellyfin:--x` on your home directory.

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

If `groupadd` says the group already exists, that's fine. Skip it and continue.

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

If the drive is auto-mounted by your desktop (for example at `/run/media/youruser/...`), unmount it first:

```bash
sudo umount /run/media/youruser/DRIVENAME
```

Add the entry to `/etc/fstab`:

```bash
sudo nano /etc/fstab
```

Add one line, matching your filesystem. Replace the UUID, `1000`, and `970` with your values, and copy the UUID from `lsblk -f` rather than typing it.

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
sudo mount -a -v
```

If `mount -a` prints an error, fix the line in `/etc/fstab` before rebooting.

Verify the ownership:

```bash
ls -ld /mnt/media
findmnt /mnt/media
```

`ls` should show your user and the `media` group. If `findmnt` prints nothing, the drive didn't mount (`nofail` hides the error). Check these:

- `lsblk -f` doesn't list the drive: check the cable and port, then replug it.
- The line is missing or commented out in `/etc/fstab`: run `grep -n media /etc/fstab`.
- The UUID doesn't match `lsblk -f`: copy it again from the output.
- The desktop already mounted the drive elsewhere: unmount it as shown above.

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

**5. Run the setup wizard and add your media libraries**

Open `http://localhost:8096`, or `http://<server-ip>:8096` from another machine. Create your admin account. The wizard lets you add libraries right away.

To add, change, or remove media paths at any time, use the Dashboard:

1. Open Jellyfin in your browser.
2. Log in with an administrator account.
3. Click your profile icon (top-right).
4. Select **Dashboard**.
5. Under **Server**, select **Libraries**.
6. Find the library you want to modify (for example Movies, TV Shows, Music). To create a new one, click **Add Media Library** instead.
7. Click the three-dot menu (`⋮`) on that library.
8. Select **Manage Library**.
9. Under **Folders**, click **+** to add a directory, or remove an existing one.
10. Click **OK** or **Save**.

Use the base path from step 3 for your option, then check that Jellyfin can read the folders before adding them. If the check prints "Permission denied", go back to step 3. The folder picker in Jellyfin only lists directories the `jellyfin` user can read, so a folder that's missing from the picker is usually a permissions problem. Note that `systemctl status jellyfin` only shows whether the service is running, not whether it can read your files.

**Option A example**

If your media is stored here:

```
/home/youruser/Media/Movies
/home/youruser/Media/TV
/home/youruser/Media/Music
```

you would configure:

| Jellyfin library | Folder path |
|---|---|
| Movies | `/home/youruser/Media/Movies` |
| TV Shows | `/home/youruser/Media/TV` |
| Music | `/home/youruser/Media/Music` |

Check that Jellyfin can read the folders:

```bash
sudo -u jellyfin ls /home/youruser/Media
```

**Option B example**

If your media is stored here:

```
/srv/media/Movies
/srv/media/TV
/srv/media/Music
```

you would configure:

| Jellyfin library | Folder path |
|---|---|
| Movies | `/srv/media/Movies` |
| TV Shows | `/srv/media/TV` |
| Music | `/srv/media/Music` |

Check that Jellyfin can read the folders:

```bash
sudo -u jellyfin ls /srv/media
```

**Option C example**

If your media is stored here:

```
/mnt/media/Movies
/mnt/media/TV
/mnt/media/Music
```

you would configure:

| Jellyfin library | Folder path |
|---|---|
| Movies | `/mnt/media/Movies` |
| TV Shows | `/mnt/media/TV` |
| Music | `/mnt/media/Music` |

Check that Jellyfin can read the folders:

```bash
sudo -u jellyfin ls /mnt/media
```

**6. Enable hardware transcoding (optional)**

**What it is and where it runs**

Transcoding is when Jellyfin converts a video on the fly into a format or quality your playing device can handle. By default the CPU does this, which is slow and can max out a laptop. Hardware transcoding hands the job to the GPU, which is faster and uses much less CPU.

Everything in this step runs on the **server**, the laptop where Jellyfin is installed. The device you cast to or play on (TV, phone, Chromecast, browser) is the **client**. The client never transcodes and needs no setup. Its job is to decide whether transcoding is needed at all:

- **Direct play:** the client supports the file's video codec, audio codec, container, and subtitle format. Jellyfin sends the file as-is, with almost no load on the server.
- **Transcode:** the client can't handle something in the file, or the connection is too slow for the bitrate. The server converts the stream first.

Casting often triggers transcoding, because Chromecast and many smart TVs have limited codec support (for example no HEVC 10-bit, no DTS audio, no image-based subtitles). If you only play common H.264 video with AAC audio, you may never need this step.

To see whether a stream is transcoding, play something on the client, then open Dashboard > Activity on the server. Each session shows **Direct Playing** or **Transcoding**, with the reason.

**6a. Find your GPU**

```bash
lspci | grep -E "VGA|3D"
```

Match the output to the table:

| Output contains | Driver package | Method in the dashboard |
|---|---|---|
| Intel | `intel-media-driver` | **VAAPI** (works on most Intel GPUs) or **QSV** (6th gen and newer) |
| AMD / Radeon | `libva-mesa-driver` | **VAAPI** |
| NVIDIA | `nvidia-utils` | **NVENC** |

On Arch, VAAPI is usually the more reliable choice for Intel, so try it first. If you have two GPUs (for example Intel plus NVIDIA on a laptop), either works. Intel VAAPI uses less power, and NVENC is faster for heavy loads.

Example for this laptop: the output is `Intel Corporation WhiskeyLake-U GT2 [UHD Graphics 620]`, so the driver is `intel-media-driver` and the method is **VAAPI**. The rest of step 6 shows the commands and settings for this GPU, with notes where AMD or NVIDIA differ.

**6b. Install the driver and check tools**

Install the driver for your GPU, plus `libva-utils` for the VAAPI check in 6d.

```bash
# Intel (this laptop)
sudo pacman -S intel-media-driver libva-utils

# AMD
sudo pacman -S libva-mesa-driver libva-utils

# NVIDIA
sudo pacman -S nvidia-utils
```

For NVIDIA, `nvidia-utils` comes with the NVIDIA driver (`nvidia` or `nvidia-open`). If `nvidia-smi` already works, skip this. For Intel GPUs older than 5th gen (Broadwell), use `libva-intel-driver` instead of `intel-media-driver`.

**6c. Give Jellyfin access to the GPU**

```bash
sudo usermod -aG render,video jellyfin
sudo systemctl restart jellyfin
```

GPU access on Linux goes through device files (like `/dev/dri/renderD128`) that only the `render` and `video` groups can read. This adds the `jellyfin` user to both groups. The restart makes the service pick up the new membership.

Confirm it worked:

```bash
groups jellyfin
```

The output should include `render` and `video`.

**6d. Verify the GPU works**

Check that the GPU device exists:

```bash
ls -l /dev/dri
```

Example output on this laptop:

```
total 0
drwxr-xr-x  2 root root         80 Dec  8 21:14 by-path
crw-rw----+ 1 root video  226,   1 Dec  9 14:44 card1
crw-rw-rw-  1 root render 226, 128 Dec  9 14:40 renderD128
```

How to read it:

- **`renderD128` exists.** This is the device Jellyfin uses, and it's the value for the VA-API device field in 6e.
- **`crw-rw-rw-` on `renderD128`.** It's readable and writable by everyone, so the `jellyfin` user can open it even before the group change takes effect. On many systems it shows `crw-rw----` with group `render` instead, and then the groups from 6c are required.
- **`card1` instead of `card0` is normal.** The number varies by machine. Jellyfin doesn't use the `card` devices, only `renderD128`.
- **One `renderD` device means one GPU.** If you have two GPUs you'll also see `renderD129`. Use the one that belongs to the GPU you want.
- **If the `/dev/dri` folder is missing,** the GPU driver isn't loaded and Jellyfin can't use the GPU.

For Intel or AMD (VAAPI), check it works as the `jellyfin` user:

```bash
sudo -u jellyfin vainfo --display drm --device /dev/dri/renderD128
```

Running it as the `jellyfin` user also confirms the group permissions from 6c worked. Success looks like a list of profiles such as `VAProfileH264Main`, `VAProfileHEVCMain`, and `VAProfileHEVCMain10`. On Intel the driver name shown should be `iHD`. A permission error means you need to restart the service or log out and back in (or reboot). A driver error means the driver package is missing or wrong.

For NVIDIA (NVENC):

```bash
nvidia-smi
```

It should list your GPU and driver version.

**6e. Set it up in the dashboard**

Go to Dashboard > Playback > Transcoding and set the following. These values are for this laptop (Intel UHD 620).

| Setting | Value |
|---|---|
| Hardware acceleration | **VAAPI** (AMD: VAAPI, NVIDIA: NVENC) |
| VA-API device | `/dev/dri/renderD128` |
| ffmpeg path | `/usr/lib/jellyfin-ffmpeg/ffmpeg` |

Use `jellyfin-ffmpeg` rather than the stock `ffmpeg` package, because it's patched and tuned for Jellyfin with GPU acceleration built in.

Under hardware decoding, tick these (the UHD 620 supports them):

- H264
- HEVC
- HEVC 10bit
- MPEG2
- VC1
- VP8
- VP9
- VP9 10bit

Do **not** tick **AV1**, since this GPU can't decode it. Also leave the **HEVC RExt** options unticked.

Then tick **Enable hardware encoding**. Leave the low-power encoder options unticked. They need extra kernel firmware settings on this generation, and ticking them can make transcodes fail. Click **Save**.

For a different GPU, tick only the codecs it supports. In `vainfo` output, `VAEntrypointVLD` means the GPU can decode that codec and `VAEntrypointEncSlice` means it can encode it. Ticking unsupported ones makes transcodes fail. Typical limits: H.264 and HEVC (8-bit) work on almost everything from the last 8 years, HEVC 10-bit and AV1 decoding need newer GPUs, and AV1 encoding is limited to very recent ones.

**6f. Optional: HDR tone mapping**

If you cast HDR video to a non-HDR TV, the colors look washed out unless Jellyfin tone-maps them. On Intel that needs OpenCL:

```bash
sudo pacman -S intel-compute-runtime
```

Then in the same dashboard page, tick **Enable Tone mapping** and leave the defaults. Skip this if you don't play HDR files.

**6g. Test it**

1. Play a video in the browser and lower the quality in the player settings (for example 720p at 2 Mbps) to force a transcode.
2. Watch GPU usage while it plays:

```bash
# Intel (this laptop)
sudo pacman -S intel-gpu-tools
sudo intel_gpu_top

# AMD or any GPU
sudo pacman -S nvtop
nvtop

# NVIDIA
watch -n 1 nvidia-smi
```

The **Video** engine (Intel), GPU decode/encode (AMD), or an `ffmpeg` process (NVIDIA) should show activity, and CPU usage should stay low.

3. Check the latest transcode log:

```bash
ls -t /var/log/jellyfin/ffmpeg-transcode-*.log | head -1
```

Search that file for `vaapi`, `qsv`, or `nvenc`. A fallback to software encoding or an error means the method isn't working.

**6h. If it fails**

- Permission errors: run `groups jellyfin` and confirm it includes `render` and `video`, then restart Jellyfin.
- Driver errors: reinstall the matching driver package from 6b.
- Still failing: try the other method for your GPU (QSV instead of VAAPI on Intel, for example).
- Nothing works: set the method back to **None** in the dashboard. Software transcoding still works, it just uses more CPU.

## Set up the same on another machine

Most of the setup is identical on every machine. Only three things change.

| Part | Same on every machine | Different per machine |
|---|---|---|
| Packages and service (steps 1 and 2) | Yes | |
| Firewall and `render,video` groups (steps 4 and 6c) | Yes | |
| GPU driver and dashboard method (6a, 6b, 6e) | | Depends on the GPU |
| Media access (step 3) | | Depends on where the media is: Option A, B, or C |
| Server address for clients | | Each machine has its own IP |

### Option 1: fresh install on a new machine

Save this script on the new machine as `jellyfin-setup.sh`. It installs Jellyfin, detects the GPU and installs the matching driver, adds the GPU groups, and starts the service.

```bash
#!/usr/bin/env bash
set -e

sudo pacman -Syu --needed jellyfin-server jellyfin-web jellyfin-ffmpeg libva-utils pciutils

gpu=$(lspci | grep -E "VGA|3D" || true)
echo "Detected GPU(s):"
echo "$gpu"

if echo "$gpu" | grep -qi intel; then
  sudo pacman -S --needed intel-media-driver
fi
if echo "$gpu" | grep -qiE "amd|radeon"; then
  sudo pacman -S --needed libva-mesa-driver
fi
if echo "$gpu" | grep -qi nvidia; then
  sudo pacman -S --needed nvidia-utils
fi

sudo usermod -aG render,video jellyfin
sudo systemctl enable --now jellyfin.service
sudo systemctl restart jellyfin

echo "Render devices:"
ls -l /dev/dri || true
echo "Done. Open http://localhost:8096 to finish setup."
```

Run it:

```bash
chmod +x jellyfin-setup.sh
./jellyfin-setup.sh
```

Then finish the parts the script can't do:

1. **Step 3:** give Jellyfin access to that machine's media (Option A, B, or C).
2. **Step 4:** open the firewall if that machine uses one.
3. **Step 5:** run the setup wizard and add libraries.
4. **6d and 6e:** verify the GPU with `vainfo` or `nvidia-smi`, then set the dashboard method and codecs for that GPU.

Use this table for the driver and method on each machine:

| GPU | Driver package | Dashboard method |
|---|---|---|
| Intel, 5th gen and newer | `intel-media-driver` | VAAPI (or QSV on 6th gen and newer) |
| Intel, older than 5th gen | `libva-intel-driver` | VAAPI |
| AMD | `libva-mesa-driver` | VAAPI |
| NVIDIA | `nvidia-utils` (plus the NVIDIA driver) | NVENC |
| No usable GPU | none | None (software transcoding) |

The script's packages and service steps are for Arch. On a different distro, the package names and the `pacman` commands change, but the groups, dashboard settings, and checks stay the same.

### Option 2: move your existing server to the new machine

Use this to keep your users, libraries, watch history, and settings instead of starting from scratch.

On the old machine, back up the config and data:

```bash
sudo systemctl stop jellyfin
sudo tar -czpf ~/jellyfin-backup.tar.gz /etc/jellyfin /var/lib/jellyfin
sudo systemctl start jellyfin
```

Copy it across (replace the address):

```bash
scp ~/jellyfin-backup.tar.gz youruser@NEW_MACHINE_IP:~/
```

On the new machine, run the setup script above first, then restore:

```bash
sudo systemctl stop jellyfin
sudo tar -xzpf ~/jellyfin-backup.tar.gz -C /
sudo chown -R jellyfin:jellyfin /etc/jellyfin /var/lib/jellyfin
sudo systemctl start jellyfin
```

After restoring:

- **Media paths:** the libraries still point at the old machine's paths. Either use the same paths on the new machine, or edit each library in Dashboard > Libraries.
- **Hardware transcoding:** the old GPU settings are restored with the config. Redo 6d and 6e for the new machine's GPU, or transcodes can fail.
- **Version:** install the same Jellyfin version or newer on the new machine. Restoring onto an older version can break the database.
- **Disk space:** `/var/lib/jellyfin` can get large. Check it with `du -sh /var/lib/jellyfin` before copying.

If you instead keep both machines running, each one is a separate server with its own libraries and users. Clients pick which one to connect to by its IP address, for example `http://<ip-of-machine>:8096`.

## Useful paths

| Path | What's in it | When you'd use it |
|---|---|---|
| `/etc/jellyfin/` | Config files | Changing server settings by hand |
| `/var/lib/jellyfin/` | Database, metadata, thumbnails, plugins | Backing up your setup, checking disk usage |
| `journalctl -u jellyfin -f` | Live service log | Watching for errors while you test |
| `/var/log/jellyfin/` | Log files | Reading older logs after a problem |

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

I added your `/dev/dri` output and how to read it to 6d. I also changed the "should see `card0`" wording there, since the number varies and yours is `card1`.
