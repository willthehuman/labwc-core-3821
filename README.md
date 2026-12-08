# labwc core for issue #3821

Coredump attached to **[labwc/labwc#3821](https://github.com/labwc/labwc/issues/3821)** —
`SIGABRT in get_root_layer when a press lands on a layer-surface scene node with no surface`.

## File

`labwc.core.zst` — zstd-compressed aarch64 ELF core, captured by `systemd-coredump`.

```
compressed    3,298,333 bytes
uncompressed 97,828,864 bytes
sha256 (uncompressed) 7255a96d5f9f846c7f6cb35ce7d85ec3e972a95590a2da8fc0464c8db456f75b
executable   /usr/bin/labwc -m
platform     aarch64, real uid 1000
```

Decompress with:

```sh
zstd -d labwc.core.zst
```

## Caveat for the maintainer

The binary is the distribution's build (OrchardLinux, Arch-based, aarch64), from
commit `97f28877a343e062f3178d201f0248cd9c2610cf` with local patches. That is why
the assert reports `src/input/cursor.c:1144` rather than the upstream line 1121 —
the patch series shifts it. Symbols are available in the core's mapped
libraries but the `labwc` executable itself is stripped.

The report in #3821 explains why this happens and suggests two one-line fixes;
the core is here for the register state and the exact scene-node contents, not
for symbolised frames.
