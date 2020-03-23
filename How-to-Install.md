## Brew

```shell script
brew install buttercrab/tools/hyeong
```

## Cargo

```shell script
cargo install hyeong
```

## Docker

```shell script
docker run -it buttercrab/hyeong /bin/bash
```

Then, `hyeong` to execute.

## Download Binary

Go to [latest release](https://github.com/buttercrab/hyeo-ung-lang/releases/latest) to download.

## Build from source

Followings doesn't need to execute `hyeong install`

### Script file
1. Windows
```cmd
curl "https://raw.githubusercontent.com/buttercrab/hyeo-ung-lang/master/install_hyeong.cmd" | cmd
```

2. Mac, Linux
```shell script
bash <(curl "https://raw.githubusercontent.com/buttercrab/hyeo-ung-lang/master/install_hyeong.sh")
```

### Make
```shell script
git clone https://github.com/buttercrab/hyeo-ung-lang.git
cd hyeo-ung-lang
make install
```

Add to your `PATH` to use.

## Uninstall

First,

```shell script
hyeong uninstall
```

Then if brew,

```shell script
brew uninstall hyeong
```