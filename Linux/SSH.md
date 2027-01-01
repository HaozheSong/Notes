# Secure Shell (SSH)

## Generate

```bash
ssh-keygen -t ecdsa -b 384 -C ""
ssh-keygen -t rsa -b 4096 -C ""
```

- `-t` key type
- `-b` key size in bits.
- `-C` key comment.
  - Default: `user@host` (username and hostname).
  - Use `-C ""` for an empty comment.

## Add to Config

File path: `~/.ssh/config`

```text
Host github.com
  User git
  IdentityFile ~/.ssh/github
  IdentitiesOnly yes

Host dev
  HostName dev.example.com
  User sora
  IdentityFile ~/.ssh/dev
  IdentitiesOnly yes
```

- `HostName` can be an IP as well
- `IdentitiesOnly`
  - `no` (default) try every available key
  - `yes` only try this key

## Setup a New Host

- Host: Ubuntu or Debian

1. Connect to the host
   1. Local: Set variables in both terminals

      ```bash
      existing_user=root
      new_user=sora
      host_alias=dev
      public_key=~/.ssh/dev.pub
      ```

   2. Local: Connect to the host from the second terminal

      ```bash
      ssh "$existing_user@$host_alias"
      ```

2. Create the user
   1. Host: Set the same new username

      ```bash
      new_user=sora
      ```

   2. Host: Create the user

      ```bash
      adduser "$new_user"
      ```

   3. Host: Grant sudo access

      ```bash
      usermod -aG sudo "$new_user"
      ```

   4. Host: Allow passwordless sudo for the new user (optional)
      - Risk: Anyone with access to this account can run any command as root without a password
      1. Open the user's sudoers file

         ```bash
         visudo -f "/etc/sudoers.d/90-$new_user"
         ```

      2. Add the rule and save the file
         - Replace `sora` with the new username if different

         ```text
         sora ALL=(ALL:ALL) NOPASSWD: ALL
         ```

      3. Check the sudoers configuration

         ```bash
         visudo -c
         ```

   5. Host: Add the user to the Docker group (optional)
      - Prerequisite: Existing `docker` group
      - Replace `sora` with the new username if different

      ```bash
      sudo usermod -aG docker sora
      ```

3. Configure public key authentication
   1. Host: Create the SSH directory with owner-only access

      ```bash
      install -d -m 700 -o "$new_user" -g "$(id -gn "$new_user")" "/home/$new_user/.ssh"
      ```

   2. Local: Append the public key

      ```bash
      ssh "$existing_user@$host_alias" "cat >> '/home/$new_user/.ssh/authorized_keys'" < "$public_key"
      ```

   3. Host: Set the file owner and group

      ```bash
      chown "$new_user:$(id -gn "$new_user")" "/home/$new_user/.ssh/authorized_keys"
      ```

   4. Host: Restrict file access to the owner

      ```bash
      chmod 600 "/home/$new_user/.ssh/authorized_keys"
      ```

   5. Local: Verify login

      ```bash
      ssh "$new_user@$host_alias"
      ```

4. Set up Zsh
   1. Host: Install Zsh

      ```bash
      apt update
      apt install zsh
      ```

   2. Host: Set the login shell

      ```bash
      chsh -s /usr/bin/zsh "$new_user"
      ```

   3. Local: Check the shell in a new SSH session

      ```bash
      ssh "$new_user@$host_alias" 'echo "$SHELL"'
      ```

      Expected output: `/usr/bin/zsh`

5. Set up Oh My Zsh
   1. Local: Connect as the new user

      ```bash
      ssh "$new_user@$host_alias"
      ```

   2. Host: Install Oh My Zsh and the autosuggestions plugin
      - Prerequisite: Git

      ```bash
      git clone https://github.com/ohmyzsh/ohmyzsh.git ~/.oh-my-zsh
      git clone https://github.com/zsh-users/zsh-autosuggestions.git \
        ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions
      ```

   3. Host: Overwrite `~/.zshrc` with the Oh My Zsh configuration
      - Theme: `simple`
      - Plugins: `git` and `zsh-autosuggestions`

      ```bash
      cat > ~/.zshrc <<'EOF'
      export ZSH="$HOME/.oh-my-zsh"
      ZSH_THEME="simple"
      plugins=(git zsh-autosuggestions)
      source "$ZSH/oh-my-zsh.sh"
      EOF
      ```
