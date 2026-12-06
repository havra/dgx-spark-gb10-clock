# DGX Spark GB10 clock / EC mailbox note

On NVIDIA DGX Spark (GB10), Linux periodically writing the system clock to
the EC-backed hardware clock can collide with fan and thermal mailbox
traffic. The GPU can then stick around a low power/clock point (reports in
the wild have shown roughly 611 MHz / 12.5 W) until the power cord is
pulled. `nvidia-smi` may show no throttle reason.

Christopher Owen described the failure in
[Your DGX Spark's clock is a ticking time bomb. Here's how to defuse it.](https://x.com/christopherowen/status/2129211527328645309)
(X, 5 Dec 2026). This repository records the workaround Ricardo Havranek
applied, with Grok Bot, on a pair of Sparks: **turn off chrony's
hardware-clock sync (`rtcsync`) so the kernel stops those periodic RTC
writes.** No reboot and no GRUB change are required. Restart the chrony
service after editing its config.

## Built with Grok / Grok Bot

Grok Bot reviewed the article against the lab's two Sparks, recommended
the chrony-only change, and applied it. This repo is documentation plus an
example snippet. It does not contain host inventory or live config files.

## What to do

1. Read your distro's `chrony.conf` (often `/etc/chrony/chrony.conf` or
   `/etc/chrony.conf`).
2. Make sure it does **not** contain the `rtcsync` directive.
3. Restart chrony (for example `systemctl restart chrony` or `chronyd`).
   Do not reboot the Spark just for this change.
4. Confirm with `chronyc tracking` that time sync is still healthy, and
   that you did not re-enable RTC writes.

If a machine is already stuck in the low-clock state, this config change
does not unstick it; that still needs a power-cord pull, as Owen describes.

## License

MIT. See `LICENSE`. The linked article remains the author's.
