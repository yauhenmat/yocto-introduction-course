# Build notes

- **Toolchain:** Bootlin AArch64 GNU/Linux toolchain, using the `aarch64-linux-` prefix (`aarch64-linux-gcc`).
- **Build:** From this directory, run `make clean && make`.
- **Runtime loader:** The executable has an `$ORIGIN` RPATH, so the loader searches the executable's directory for `libmessage.so`. Keep the executable and library together.
- **Issue resolved:** The toolchain uses the `aarch64-linux-` prefix rather than `aarch64-linux-gnu-`; set `CROSS_COMPILE` to match the installed toolchain.

The captured dependency and symbol inspection is in [readelf-output.txt](./readelf-output.txt).

## Optional hardware transfer

Copy the executable and shared library to the ARM64 target with:

```sh
scp hello libmessage.so root@192.168.113.1:/tmp/hello-shared
```

## Optional hardware run

```text
root@OpenWrt:~# uname -a
Linux OpenWrt 5.15.167 #0 SMP Wed Dec 23 12:26:19 2026 aarch64 GNU/Linux
root@OpenWrt:~# ls -l /tmp/hello-shared
-rwxr-xr-x    1 root     root          8904 Dec 29 23:09 hello
-rwxr-xr-x    1 root     root          8064 Dec 29 23:10 libmessage.so
root@OpenWrt:~# cd /tmp/hello-shared
root@OpenWrt:/tmp/hello-shared# ./hello
Hello from a shared library!
```
