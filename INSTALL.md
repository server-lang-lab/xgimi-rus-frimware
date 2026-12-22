# Quick install guide

1. **Flash the ORIGINAL firmware first.** Download the release asset labelled
   `<model>/<version>/orig/<file name>` (FULLBIN) for your model, unpack the
   RAR and flash it (steps 3-5 below).
2. **Then flash the matching Russian firmware** — the release asset labelled
   `<model>/<version>/ru/<file name>` (MINI V6.12.43 / RS10 V6.12.28 v3.2, or FULL V6.12.54 /
   RS10 V6.13.15 v3.6 from release `firmware-2026-12.1`) — same revision code
   (XM03D/XM03P/XM03E/XM13D/XM13F/XM03F/XM13M/XM03M/XM03S/XM13S/XM23S) as the
   original you just installed. For H6 check which revision YOUR unit is
   (G0024 / G0037 / G0014 / G0018 / G0054) and take the matching file.
   **Note:** release `firmware-2026-12.1` contains Russian builds only — the
   V6.12.54 / V6.13.15 originals are not included yet, so step 1 still uses
   the V6.12.43 original from release `firmware-2026-12`.
3. USB stick: >=4 GB, **FAT32**, the `.bin` image in the **ROOT** of the stick,
   file name **unchanged**. For a downgrade put an empty `factory.txt` in the
   root, otherwise the firmware is not seen.
4. On the projector:
   - INUI 3.x (blue settings background): Local apps -> System settings ->
     System upgrade -> USB upgrade -> "update file detected" -> confirm;
   - INUI 4.x (black): side menu System -> USB upgrade -> "package detected"
     -> confirm. If it says "USB not detected" — use a USB 2.0 port.
5. Flashing: the projector powers off by itself (fans at max), ~5 minutes,
   then powers on by itself (otherwise use the body button). First boot is
   partly in Chinese — normal.
6. Russian UI: app **Changer_XGIMI / XGIMI_Switch** -> language -> second
   item; restart = short press of the power button on the remote.
7. First-boot activation key (Provision screen): generate it with
   `generator/xgimi-keygen.exe` from the serial number; enter lowercase,
   no spaces. If no keyboard appears — tap the input field; after a full
   factory reset the key is asked again (normal).
8. Dead remote after flashing: hold Back+Home for ~5 seconds.
