# Lock Down SSH Connections To A Mac

I set up my MBP to be able to act as a host device that my iPad and iPhone can
remotely connect to via SSH and my tailnet through tools like
[Herdr](https://herdr.dev/). One of the key things that setup required was
toggling on a potentially dangerous macOS setting called "Remote Login" (under
_General_ > _Sharing_).

Turning on _Remote Login_ as is and getting the devices connected was a good
initial experiment to make sure I could get the whole thing working. However,
leaving my machine fully-exposed to SSH connections, especially if I ever take
my laptop somewhere with a public network (like coffee shop wifi), is a
dangerous game.

I needed to harden my machine by restricting SSH connections as much as
possible. To do that, I added `100-hardening.conf` to my
`/etc/ssh/sshd_config.d/`. There isn't much else in that directory, but the
`100-` prefix ensures `sshd` picks it up first.

```conf
# Keys only: no password guessing from anywhere
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
AllowUsers josh
MaxAuthTries 3
LoginGraceTime 20

# Refuse logins that don't come from the tailnet (or this Mac itself)
Match Address *,!100.64.0.0/10,!fd7a:115c:a1e0::/48,!127.0.0.1,!::1
    DenyUsers *
```

I've added my iPad's public key to the set of authorized SSH keys on my MBP.
There is no reason to allow any password-based access. Those first two options
(`PasswordAuthentication` and `KbdInteractiveAuthentication`) being `no` handle
that.

I then restrict what users I'm allowed to SSH in as. Not root (`PermitRootLogin no`) and only `josh` (`AllowUsers josh`).

I also limit how much an automated process could attempt a bunch of connections
with limiting a connections number of retries to `3` and preventing a connection
that has been idle for more than 20 seconds (`LoginGraceTime 20`).

The last piece that helps tie this together is only authorizing connections that
come from the Tailscale address range (`Match Address`). I have set up my
devices manually via Tailscale and SSH connections in practice will pass through
my tailnet tunnel to authorize. Connection attempts from anywhere else are
denied.

My system seemed to have picked up the changes and restarted itself. However, I
ran the following to be sure that `sshd` was running with the new config.

```bash
sudo launchctl kickstart -k system/com.openssh.sshd
```

See `man sshd` for more details.
