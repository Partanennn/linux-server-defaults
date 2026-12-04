# linux-server-defaults
Defaults to harden a linux server.

## cloud-init.yml
Default user for cloud servers that is used in ansible roles as sudo user.

## Roles

### user

- Checks sudoless group is present
- Creates <b>jorma</b> if not present already. Should be there already so just checking.
  - Also checks that jorma has ssh key and groups "sudoless", "sudo" and "adm"
- Copies master node public ssh key to jorma
- Makes sudo passwordless for group sudoless

### firewall (WIP)

- Installs ufw
- Opens port 22/ssh
- Denies all incoming traffic by default
- Allows all outgoing traffic by default
- Enables firewall
- Restarts firewall

### nice-to-haves (WIP)

- Installs git, tree, openssh-server, neovim
