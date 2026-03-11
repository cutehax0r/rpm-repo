# Cutehax0r PRM Repository

Visible at: https://cutehax0r.github.io/rpm-repo/

## How do I install these packages?

## Documentation

`man rpm` or check [RPM's documentation](https://rpm.org/docs/). Your distribution may require you
to use [dnf](https://man7.org/linux/man-pages/man8/dnf.8.html) or
[yum](https://man7.org/linux/man-pages/man8/yum.8.html).

## Requirements

If you're developing this on macOS or a non-redhat Linux you're going to run into issues with the
apt-repository build process. Use a [podman](https://podman-desktop.io/) shell for the RPM steps:
`createrepo_c` and `rpm --addsign` steps. As this requires GPG setup it's easier to do everything
inside a container.

You'll need to have created some signing keys in advance.
```sh
gpg --with-colons --gen-key
gpg --list-secret-keys --keyid-format LONG 
```
If you run `gpg --list-secret-keys --keyid-format LONG` you will see some output.  The "keyid" you
need on the "sec" line. It's a long hash  that follows the "/".  For example:

```sh
gpg --list-secret-keys --keyid-format LONG
[keyboxd]
---------
sec   ed25519/THEKYEYIDISHERE 2026-01-01 [SC] [expires: 2029-01-01]
      THISISANOTHERIDHERE
uid                 [ultimate] My Name <myname@example.com>
ssb   cv25519/anotherkeyidhere 2026-02-25 [E] [expires: 2029-01-01]
```
The key-id would be `THEKYEYIDISHERE` you'll need that for the `cat` step later on. You'll also need
`THISISANOTHERIDHERE` to export the key.

```sh
gpg --export-secret-keys --armor THISISANOTHERIDHERE > private.asc
```
Using `private.asc `is a good idea because there is a git ignore to prevent you from accidentally
committing it.

You'll also need to export the public key so people can setup the repo:

```sh
gpg --export --armor THISISANOTHERIDHERE > public.asc
```

And then you're ready to do all of the podman work.

```sh
podman machine start
podman pull fedora:latest
podman run --rm -it -v /Users/you/rpm-repo:/repo  -w /repo fedora:latest /bin/bash
dnf install -y rpm-sign rpmdevtools createrepo_c gnupg
mkdir -p ~/.gnupg
chmod 700 ~/.gnupg

cat > ~/.gnupg/gpg.conf << EOF
 pinentry-mod loopbac
EOF

cat > ~/.gnupg/gpg-agent.conf << EOF
 allow-loopback-pinent
EOF

gpg --pinentry-mode loopback --passphrase 'YOURPASSWORD' --import /repo/private.asc
cat > ~/.rpmmacros << EOF
%_signature gpg
%_gpg_name YOURKEYID
%_gpg_path /root/.gnupg
%_gpgbin /usr/bin/gpg
%_gpg_digest_algo sha256
%_gpg_sign_cmd %{__gpg} \
--batch --yes --pinentry-mode loopback \
--passphrase 'YOURPASSWORD' \
-u %{_gpg_name} \
-sbo %{__signature_filename} %{__signature_input}
EOF

chmod 600 /root/.gnupg/*
set +H

for f in /repo/RPMS/**/*.rpm; do
rpm --addsign "$f"
done

  gpg --detach-sign --armor /repo/repodata/repomd.xml
```

Finally, you can delete your private key:
```sh
rm private.asc
```

and `git add .`, `git commit -m "add some rpms"`, `git push`.

Finally, you'll want to make sure github pages is setup to host from the 'main' branch.


## Testing

```sh
podman run -it --rm --network slirp4netns:mtu=1500 fedora:latest /bin/bash
rpm --import https://cutehax0r.github.io/rpm-repo/public.asc

cat > /etc/yum.repos.d/proj.repo << EOF
[proj]
name=proj repo
baseurl=https://cutehax0r.github.io/rpm-repo
enabled=1
gpgcheck=1
gpgkey=https://cutehax0r.github.io/rpm-repo/key.asc
EOF

dnf install --disablerepo="*" --enablerepo="proj" proj
```

# Wishlist

  * Basic functionality

    * Push this repo up to github.

    * Make this exposed on github pages.

    * Test that we can clone add the repo to fedora and install via podman

    * Build a workflow for proj that will checkout the repo, add the rpms, rebuild and sign releases

  * Build a makefile to help with maintenance.

    * `release-all` - builds latest version of all taps

    * `release FOO` - updates a particular project

    * `unrelease FOO` - deletes the most recent release of `foo` and makes the previous version current

    * `unrelease FOO VERSION` - deletes a specific version of foo (rolling back head if required

    * `lint` - checks for syntax issues.

    * `test` - some kind of docker/container/emu "test that it installs on a clean system" test

    * `test FOO` - test a specific formula only

    * `test FOO version` - test a specific formula version only

    * `deploy` - Take all the local changes and make them public `git push`

