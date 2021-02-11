This little bit focuses more on VyOS and getting used to using it.

### FW01

In `conf`:

```
# set system login user tao
# set system login user tao authentication plaintext-password _enter password here_
# commit
# save
```
This should add a user, and the user will already have admin privileges (the devs removed setting the level).

### VIEWPORTAL

Go to Viewportal and use Putty to login to 192.168.4.32:2222. In the home directory is /.ssh/. Go into /.ssh/ and `ssh-keygen`. Skip entering a file name (it will be called `id_rsa` by default). Enter a passphrase. It will create `id_rsa` and `id_rsa.pub` in /.ssh/. Use scp to move the `id_rsa.pub` to fw01.

`scp id_rsa.pub tao@10.0.17.146:/home/tao/.ssh/`

It'll ask you to enter the user's password and then it should show that it has moved `id_rsa.pub` properly.

### FW01

You should see .ssh has `authorized_keys` and `id_rsa.pub`. Or at least `id_rsa.pub`. While on the account tao, go into `conf`:

`loadkey tao /home/tao/.ssh/id_rsa.pub`

Ensure that the text in `authorized_keys` and `id_rsa.pub` is the same. This will allow you to ssh from Viewportal's cyber.local Putty into fw01 without entering tao's password, but instead the passphrase for the public key.

**This page is subject to edit- there was a requirement to find a log excerpt in splunk that shows an RSA based login, but none were initially found**