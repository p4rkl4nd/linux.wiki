# Generate SSH Keys and Use them to Login to a Remote Shell

The CSC271 class at Parkland has just deployed a new server (csc271.p4rkl4nd.net) to provide students with a remote bash
shell.  This will allow students to experiment with user level commands and tasks common to a Unix environment.

The admin team have come up with a compromise regarding first time login, and ssh session authentication.  Students will
be given a one time password (must be changed on first login).  This password will be disabled either a week after it is
created or after the admins find a file `~/.csc271_ssh-ok` in a users home directory.  Users are expected to use this
initial time period to setup ssh key authentication to the server.  The following is a quick guide to this process for a
user named `testy`.

Login to the machine for the first time using the password given to you. You will be required to immediately change your
password.  It will log you out automatically when it is done.

```sh
ssh testy@csc271.p4rkl4nd.net
# Changed Password
```

Login to the machine again and create the `.ssh` directory and `.ssh/authorized_keys` file with the correct permissions.

```
ssh testy@csc271.p4rkl4nd.net
mkdir ~/.ssh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
chmod 700 ~/.ssh
exit
```

Generate a key for yourself and copy the public key part to the remote `authorized_keys` file.

*Note: `~/.ssh` is the traditional location for private keys and the `authorized_keys` files for a user account.*

```sh
ssh-keygen -t ed25519 -C testy@csc271 -f .ssh/testy-csc271
cat .ssh/testy-csc271.pub | ssh testy@csc271.p4rkl4nd.net "cat >> .ssh/authorized_keys"
ssh -i .ssh/testy-csc271 testy@csc271.p4rkl4nd.net
touch ~/.csc271_ssh-ok
exit
```

To prove that this process works you can use `testy`'s private key below.  If you have difficulty with your key and
account, you could try to add your public key to `/home/testy/.ssh/authorized_keys`.  Just be sure to append it (i.e.
don't remove `testy`'s public key).  If that works, then the issue on your account is probably a permissions problem.

*Note: Even though public keys often contain 'comments' that mimic user names (ie. `testy@csc271`), they are not*
*actually assigned to any account.  Keys can be reused across any number of accounts.  E.g. it's common to have a single*
*private key that is used for shell access, git repository management, file transfer, automation, etc.*

```
-----BEGIN OPENSSH PRIVATE KEY-----
b3BlbnNzaC1rZXktdjEAAAAACmFlczI1Ni1jdHIAAAAGYmNyeXB0AAAAGAAAABDcFzszry
2SFr7Ng/PVy9Y5AAAAGAAAAAEAAAAzAAAAC3NzaC1lZDI1NTE5AAAAILZxcyT/sjae/wbA
bdtdhlEswIutEXizkMRvsm485iu5AAAAkDdFaLkWEGAQxuGjvd0gGnU3ecO+F7dCKHLUDg
uIlnwgVhUN97XQyihoqwgys8FEfaGxeTMtNuk43hWDk8vQ/uhuihRqYrCaTY+7deTi5P4G
TH+4cJCfoKKHA2SbyKyKh/B5v0W19EaljSHBzuiaBIxH4qynoH2NwQ6V8ip+a4MGKoxBD2
AzYmPPuXpvBid4Sw==
-----END OPENSSH PRIVATE KEY-----
```

## References:

[Understanding the SSH Encryption and Connection Process](https://www.digitalocean.com/community/tutorials/understanding-the-ssh-encryption-and-connection-process)
