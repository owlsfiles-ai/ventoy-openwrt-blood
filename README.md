# ventoy-openwrt (Blood edition)

Helper for the Ventoy **OpenWrt plugin**, which lets Ventoy boot an
OpenWrt `.img` file (see the
[Ventoy OpenWrt docs](https://www.ventoy.net/en/doc_openwrt.html)).

This re-implements upstream's three shell scripts (`pack.sh`,
`newver.sh`, `ventoy_openwrt_squashfs.sh`) as one program.

This is the **Blood edition**; a functionally identical
rust edition lives in
[ventoy-openwrt-rust](https://github.com/owlsfiles-ai/ventoy-openwrt-rust).
Upstream project: https://github.com/ventoy/OpenWrtPlugin

## Usage

```sh
# Add a new OpenWrt release: unpack current ventoy_openwrt.xz, download
# kmod-dax_*.ipk + kmod-dm_*.ipk for the release, then:
ventoy-openwrt newver kmod-dax_*.ipk kmod-dm_*.ipk
# -> modules in ventoy_openwrt/<kernel>/<64|generic|legacy>/, repacked

ventoy-openwrt pack ventoy_openwrt -o ventoy_openwrt.xz
ventoy-openwrt inspect openwrt-...-combined-squashfs.img
ventoy-openwrt squashfs-fix [--dry-run] openwrt-...-combined-squashfs.img[.gz]
```

## Notes and honest limits

- Improvements over the scripts: no unquoted-variable word
  splitting, `.ipk` files are kept unless `--delete-ipk`, `--dry-run`
  for `squashfs-fix`, truncated images are rejected, `.ipk` extraction
  happens in a fresh temp directory with `--no-same-owner
  --no-same-permissions`, and a crafted partition table cannot make
  `squashfs-fix` pad more than 4 GiB.
- `squashfs-fix` pads a combined-squashfs image (MBR or GPT) so
  partition 2 fits inside the file, exactly like upstream.
- Requires system `tar` + `xz` for `pack`/`newver` and `gzip` for
  `.img.gz` input, like upstream.

Upstream issues found during this rewrite were reported at https://github.com/ventoy/OpenWrtPlugin/issues/10

## Build

```sh
blood test .
blood check .
blood build . -o ventoy-openwrt
./ventoy-openwrt --help
```
Requires the Blood toolchain (`blood` on PATH). No external packages.

## Licence

GPL-3.0-or-later. Adapted from the upstream Ventoy project named
above (GPL-3.0 where upstream states one); not affiliated with or
endorsed by the Ventoy project. Windows-derived template binaries,
where relevant, are not included and remain their owners' property.
