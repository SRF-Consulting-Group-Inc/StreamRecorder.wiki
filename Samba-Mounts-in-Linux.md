StreamRecorder is developed targeting a Linux (Debian/Ubuntu) environment. In some scenarios, it may be useful to record video to a Samba (Windows) network file share. This can be done in a few steps, as described in the [Ubuntu Docs](https://ubuntu.com/server/docs/how-to/samba/mount-cifs-shares-permanently/)

First, install CIFS:

```
sudo apt-get install cifs-utils
```

Create a directory for mounting the share:

```
sudo mkdir /mnt/video
```

Then, edit your fstab file (e.g., `sudo nano /etc/fstab`), and add a line like the following at the end:

```
//servername/servershare/sharedir        /mnt/video/         cifs    defaults,credentials=/home/{user}/.smbcreds,uid={uid},gid={gid}   0       0
```

replacing {user}, {uid}, and {gid} with the appropriate values for the given user.

Before this will work, you must also create the `.smbcreds` file containing the server credentials. First, create the file and open it for editing:

```
nano ~/.smbcreds
```

Enter your Windows username and password in the file:

```
username={msusername}
password={mspassword}
```

replacing {msusername} and {mspassword} with the appropriate values. Save and exit the editor, and change the file permissions to make your credentials more secure:

```
chmod 600 ~/.smbcreds
```

Finally, test mounting the share by running:

```
sudo mount /mnt/video
```

If there are no errors, reboot the computer to ensure the remote share mounts automatically. Note that if the remote server becomes unreachable, the recording computer may present errors during the boot process because the share won't be able to mount.

Once this is setup, you may proceed with setting up StreamRecorder as per the instructions in the Readme.