# Motivation

We start with rust/cargo on linux to make it work with nix as backend, see https://github.com/NixOS/nix/pull/8699 for this


https://lastlog.de/blog/libnix_roadmap.html#cargo-with-nix-support

https://github.com/NixOS/nix/pull/8699

# Working branch

https://github.com/nixcloud/cargo/tree/libnix-0.79.0

https://github.com/Anillc/nixrs/pull/1

# ~/.cargo content

```
[nix-shell:~/nix]$ ls -lathr ~/.cargo
total 200K
-rwxr-x---  1 nixos users    0 Apr 11 15:33 .package-cache
drwxr-x---  5 nixos users 4.0K Apr 11 15:33 registry
-rwxr-x---  1 nixos users    0 Apr 11 15:33 .package-cache-mutate
drwxr-x---  4 nixos users 4.0K Jul 11 14:53 git
-rwxr-x---  1 nixos users 180K Jul 23 09:29 .global-cache
drwxr-x---  4 nixos users 4.0K Jul 23 09:29 .
drwxr-x--- 19 nixos users 4.0K Jul 23 11:18 ..
```
