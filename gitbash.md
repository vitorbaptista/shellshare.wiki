# GitBash

[GitBash](https://gitforwindows.org/) gives a very basic bash shell to run on Windows, but it doesn't come with script.

However, there's a workaround which involves adding [busybox](https://packages.msys2.org/base/busybox) to your GitBash.

[This script](./get_shellshare.sh) installs busybox and shellshare.

You can save this script
```bash
#!/bin/bash
#
#  if file is accessible from the web:
# /bin/bash -c "$(curl -fsSL https://location.to/file/get_shellshare)"

pushd () {
    command pushd "$@" > /dev/null
}

popd () {
    command popd "$@" > /dev/null
}

# Download script
if [[ ! -x /usr/bin/script ]]; then
    mkdir busybox
    pushd busybox
    curl -O http://repo.msys2.org/msys/x86_64/busybox-1.23.2-1-x86_64.pkg.tar.xz
    tar Jxf busybox-1.23.2-1-x86_64.pkg.tar.xz
    mv usr/bin/busybox.exe /usr/bin/busybox.exe
    if [[ $? -gt 0 ]]; then
        echo "You may need to install gitbash under your own user or run this as an administrator."
        exit 1
    fi
    ln -s /usr/bin/busybox.exe /usr/bin/script.exe
    popd
    rm -rf busybox
fi

# Download shellshare
if [[ ! -f shellshare ]]; then
    curl -sLO shellshare https://get.shellshare.net
fi

hash python 2>/dev/null || { echo >&2 "Install python and make sure is accessible by gitbash."; exit 1; }


```

and run it as:

```bash
/bin/bash get_shellshare.sh
``` 

Thanks to Mike Renfro ([@mikerenfro](https://github.com/mikerenfro)) for knowing about busybox and all the patience to test it across the world :wink: 