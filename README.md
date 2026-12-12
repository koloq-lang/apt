# Koloq apt repository

The Debian and Ubuntu packages of [Koloq](https://koloq.org), for amd64 and arm64,
signed by the key `298A85E4AF4580427A4F32A2A98BB8E1C58C1B29`.

```sh
sudo install -d /etc/apt/keyrings
curl -fsSL https://koloq-lang.github.io/apt/koloq.gpg | sudo tee /etc/apt/keyrings/koloq.gpg >/dev/null
echo "deb [signed-by=/etc/apt/keyrings/koloq.gpg] https://koloq-lang.github.io/apt stable main" | sudo tee /etc/apt/sources.list.d/koloq.list
sudo apt update
sudo apt install koloq            # the toolchain; or koloq-runtime, to run programs
```

`koloq` gives the commands of the current version in `/usr/bin`. Each version is also a
package of its own, `koloq-<version>`, installed under `/usr/lib/koloq/<version>/`
beside the others. The repository keeps the last 3 versions.
