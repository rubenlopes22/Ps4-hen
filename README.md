# kern_dumper — PS4 14.04 kernel offset probe

userland kernel base + gadget scanner for PS4 fw 14.04 port work.
runs from webkit RCE stage, before kexploit fires.

---

## what this does

1. **SIDT** reads IDT descriptor from user ring (always accessible)
2. walks backwards from IDT base by page until `\x7fELF` = kbase
3. parses ELF phdrs to get kernel image size
4. scans kernel .text for byte signatures of known functions
5. resolves RIP-relative operands for pointer gadgets (prison0, rootvnode, allproc, sysent)
6. sends offset table to receiver.py on your PC over TCP

---

## step-by-step setup

### step 1 — fill in 14.02 offsets

open `tools/offsets_1402_template.txt` and fill in every `0x0` from your
existing DeadHEN/GoldHEN/akatsuki 14.02 offset list.

### step 2 — extract signatures from your kernel dump

```bash
python3 tools/extract_sigs.py kernel_1402.bin tools/offsets_1402_template.txt --siglen 12
```

copy the output `SIG_*` arrays and paste them into `probe/kprobe.c`,
replacing the `// FILL` stubs.

### step 3 — set receiver address

in `probe/payload_entry.c` set:
```c
#define RECEIVER_HOST  "YOUR_IP_HERE"   // your PC IP or Cloudflare tunnel IP
#define RECEIVER_PORT  9999
```

### step 4 — start receiver on your PC

```bash
python3 receiver/receiver.py --port 9999 --out offsets_1404.txt --header offsets_1404.h --fw 1404
```

leave it running.

### step 5 — build and deploy probe

compile `probe/kprobe.c` + `probe/payload_entry.c` with your PS4 toolchain
(ps4-openorbis-toolchain or clang targeting x86_64-scei-ps4):

```bash
clang --target=x86_64-scei-ps4 -O2 -fno-stack-protector \
      -Iprobe probe/kprobe.c probe/payload_entry.c \
      -o probe/kprobe.elf
```

wire `ps4_probe_entry()` into your webkit RCE payload as the native
function called after JIT stub setup (same pattern as existing HEN payloads).

### step 6 — trigger on PS4

visit your exploit page on the PS4 (14.04). the probe fires, your PC
receives the offset table:

```
============================================================
  PS4 kernel probe result  —  2026-12-04 07:40:00
  firmware guess: 14.0x (label: 1404)
============================================================
  kbase      = 0xffff800012340000  (28.0 MB image)

  [OK ]  copyin       = 0xffff8000123a1b40  (+0x003a1b40)
  [OK ]  copyout      = 0xffff8000123a1c20  (+0x003a1c20)
  [OK ]  setuid       = 0xffff80001236f800  (+0x002f4800)
  [OK ]  prison0      = 0xffff800013b40200  (+0x01940200)
  [OK ]  rootvnode    = 0xffff800013c10080  (+0x020100080)
  [OK ]  allproc      = 0xffff800013b30000  (+0x01930000)
  [OK ]  sysent       = 0xffff800013a00000  (+0x01800000)

  found:   copyin, copyout, setuid, prison0, rootvnode, allproc, sysent
============================================================
```

receiver also writes `offsets_1404.txt` and `offsets_1404.h` automatically.

### step 7 — patch your kexploit

paste the `OFFSET_*` defines from `offsets_1404.h` into your 14.04 kexploit
port, replacing the 14.02 hardcoded values.

---

## if some gadgets show [MISS]

the sig bytes didn't match — Sony may have changed that function.
fix:
1. if you can get a 14.04 kernel dump another way, re-run extract_sigs.py against it
2. or disassemble the 14.02 function further to find a more stable sequence
   (avoid branch targets and call displacements — they change most)
3. update the `SIG_*` bytes and redeploy

---

## files

```
probe/
  kprobe.h            — API header
  kprobe.c            — scanner implementation
  payload_entry.c     — entry point wired from webkit RCE payload

receiver/
  receiver.py         — TCP listener, prints offset table, writes .txt + .h

tools/
  extract_sigs.py     — extract byte sigs from kernel_1402.bin
  offsets_1402_template.txt  — fill with your known 14.02 offsets
```
