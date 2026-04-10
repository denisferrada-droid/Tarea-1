# Tarea-1

The first thing you need to do to work with github is to actually configure git.
1. Make sure you have git installed:
```bash
eval git version
git version 2.50.1 (Apple Git-155) # output
```
2. Follow git documentation to create [authentication](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) and [signing](https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key) keys. This requires some utilities that are usually provided by your OS. 

3. Create a .gitconfig file in your home directory.

```bash
cat >> .gitconfig <<EOT
[user]
        name = <your-name>
        email = <your-email>
        signingKey = <your-signing-key-id>
[pull]
        rebase = true
[commit]
        gpgSign = true
EOT
```
3.1. How do I find out my private signing key: 
```bash
gpg --list-secret-keys --keyid-format/long
[keyboxd]
---------
sec   rsa4096/XXXXXXXXXXXXXXXX 2026-04-10 [SC] # 16-char-long string is your key
      SOME_LONG_SHIT_SHOULD_BE_DISPLAYED_HERE
uid                 [ultimate] <your-name> <your-email>
```
3.2. How do I get my public signing key?
```bash
gpg --armor --export your-private-key
# You should see something like this
-----BEGIN PGP PUBLIC KEY BLOCK-----

```
4. Once you get this sorted, branch off to a new branch.

```bash
git checkout -b <your-branch-name>
```
