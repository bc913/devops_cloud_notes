# Git setup

## Single account

1. Generate ssh key locally
```bash
ssh-keygen -t ed25519 -C "you@example.com" -f ~/.ssh/github_osman_key
# Skip passphrase 
```

If port 22 is blocked on your network, add Hostname ssh.github.com and Port 443 under Host github.com in ~/.ssh/config.

2. It generates public (github_osman_key.pub) and private (github_osman_key) keys under `~/.ssh`

3. Copy the public key with the following command:
```bash
$ cat ~/.ssh/github_osman_key.pub
# Then select and copy the contents of the github_osman_key.pub file
# displayed in the terminal to your clipboard
```

4. Register the public key to git hosting platform of your choice
- Github
	- Settings->Access->SSH and GPG Keys
	- SSH Keys->New SSH keys
	- Enter title and select `Authentication Key` for `Key Type`
	- Paste the public key to `Key` section
	- Click `Add SSH key`


5. Setup configuration files:

Option 1:
- ~/.ssh/config
```ini
Host *
    AddKeysToAgent yes
    # macOS only: also store the passphrase in Keychain so it survives reboots
    #UseKeychain yes
```

- ~/.gitconfig

```ini
[user]
    name = Jane Doe
    email = jane@personal.com
    useConfigOnly = true
[core]
    sshCommand = ssh -i ~/.ssh/github_osman_key -o IdentitiesOnly=yes
    # You can add pass AddKeysToAgent here also
    #sshCommand = ssh -i ~/.ssh/github_osman_key -o IdentitiesOnly=yes -o AddKeysToAgent=yes
    
```

Option 2:

- ~/.ssh/config
```ini
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_osman_key
    IdentitiesOnly yes
    AddKeysToAgent yes

```

- ~/.gitconfig
```ini
[user]
    name = Jane Doe
    email = jane@personal.com
    useConfigOnly = true

```



6. Test the key
```bash
ssh -T git@github.com  # Expect non error
```
> If AddKeysToAgent not used, add the key as follows
```bash

eval "$(ssh-agent -s)"

ssh-add l

ssh-add /home/.ssh/github_osman_key

# To confirm
ssh-add l
```


7. Reflect changes to local repos
- Existing:
    - Locally: Change each repos url one by one
    
```bash
git remote -v
git remote set-url origin git@github.com:<owner>/<repo>.git
# Test
git fetch
```

    - Globally: Run ` git config --global url."git@github.com:".insteadOf "https://github.com/" ` or edit `~/.gitconfig` as follows:
    
```toml
[url "git@github.com:"]
    insteadOf = https://github.com/
```
> To confirm `git ls-remote --get-url origin`

## Handling multiple accounts
- Generate the key for each account and register as explained above sections.
- In order to work with multiple accounts, place each git repo per account under the same directory that represents the corresponding account.

Option 1:
- ~/.ssh/config
```ini
Host *
    AddKeysToAgent yes
    # macOS only: also store the passphrase in Keychain so it survives reboots
    UseKeychain yes
```

- ~/.gitconfig
```ini
[user]
    useConfigOnly = true          # refuse to commit outside the two folders instead of guessing

[includeIf "gitdir:~/code/personal/"]
    path = ~/.gitconfig-personal
[includeIf "gitdir:~/code/work/"]
    path = ~/.gitconfig-work

```

- ~/.gitconfig-personal
```ini
[user]
    name = Jane Doe
    email = jane@personal.com
[core]
    sshCommand = ssh -i ~/.ssh/id_ed25519_personal -o IdentitiesOnly=yes
[url "git@github-personal:"]
    insteadOf = git@github.com:
    insteadOf = https://github.com/
```
- ~/.gitconfig-work

```ini
[user]
    name = Jane Doe
    email = jane@company.com
[core]
    sshCommand = ssh -i ~/.ssh/id_ed25519_work -o IdentitiesOnly=yes
[url "git@github-work:"]
    insteadOf = git@github.com:
    insteadOf = https://github.com/
```



Option 2:

- ~/.ssh/config
```ini
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal
    IdentitiesOnly yes
    AddKeysToAgent yes

Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes
    AddKeysToAgent yes

```

- ~/.gitconfig
```ini
[user]
    useConfigOnly = true          # refuse to commit outside the two folders instead of guessing

[includeIf "gitdir:~/code/personal/"]
    path = ~/.gitconfig-personal
[includeIf "gitdir:~/code/work/"]
    path = ~/.gitconfig-work

```

- ~/.gitconfig-personal
```ini
[user]
    name = Jane Doe
    email = jane@personal.com
[url "git@github-personal:"]
    insteadOf = git@github.com:
    insteadOf = https://github.com/
```
- ~/.gitconfig-work

```ini
[user]
    name = Jane Doe
    email = jane@company.com
[url "git@github-work:"]
    insteadOf = git@github.com:
    insteadOf = https://github.com/
```


## ~/.gitconfig
- Some useful configuration

```ini

[init]
	defaultBranch = master

[pull]
	rebase = false

[push]
	default = current
	autoSetupRemote = true

# This automatically rewrites any https://github.com... URLs to use SSH (git@github.com:...).	
[url "git@github.com:"]
	insteadOf = https://github.com
	
# To activate signing for each commit
[user]
	# Point to your PUBLIC key to enable SSH commit signing
	signingkey = ~/.ssh/github_osman_key.pub
[gpg]
	format = ssh
[commit]
	# Automatically sign every commit with your SSH key
	gpgsign = true


```

- Test it
```bash
ssh -T git@github-personal     # expect: Hi <personal-username>!
ssh -T git@github-work         # expect: Hi <work-username>!

```

## References
- https://www.youtube.com/watch?v=X40b9x9BFGo
- https://www.youtube.com/watch?v=yVP3sYgd0bY


- [](https://www.builder.io/m/explainers/ai-agents-in-software-development)

https://github.com/orgs/community/discussions/182197

https://medium.com/@FrankGoortani/git-best-practices-and-ai-driven-development-rethinking-documentation-and-coding-standards-bca75567566a

https://github.com/kurdin/ai-coding-best-practices-for-modern-development
