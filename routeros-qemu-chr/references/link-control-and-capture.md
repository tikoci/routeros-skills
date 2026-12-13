# Link Control and Capture — RouterOS CHR with QEMU

Lab faults and per-NIC capture from the QEMU human monitor (HMP), with no restart and no
host privileges. Everything here was measured by tikoci/quickchr on QEMU 11.1.x with
RouterOS 7.25.x unless a line says otherwise; the sources are in the footnotes.
quickchr wraps each of these (`link()`, `fault()`, `capture`, `pause()`, `reset()`); this
file is the plain-QEMU layer underneath.

Netdev ids below are the `id=` of a `-netdev` (`net1`, …), not RouterOS port names.

## Carrier: `set_link`

```text
(qemu) set_link net1 off
(qemu) set_link net1 on
```

- **One NIC, one end.** It changes carrier on this QEMU's NIC only. On a socket link the far
  end keeps `running=yes`, so a one-ended `off` is a silent member. A cable pull is `off`
  on **both** VMs. RouterOS shows the port `running=no` and still `disabled=no`.
- **Nothing persists.** A new QEMU process starts every NIC up. Repeating a state is
  accepted.
- **Replies:** success is an empty reply; an unknown id is
  `Error: Device '<id>' not found`.
- **No read-back.** `info network` looks the same after `set_link … off`, so HMP cannot tell
  you a NIC's carrier. Track it yourself.[^link]

## One-way drops: `filter-redirector` into a `null` chardev

QEMU has no netem: no netdev has a delay, loss or rate option. A redirector with only an
`outdev` consumes every frame it sees, which makes a 100 % one-direction blackhole while
carrier stays up on both ends:

```text
(qemu) chardev-add null,id=fault1-sink
(qemu) object_add filter-redirector,id=fault1,netdev=net1,queue=rx,outdev=fault1-sink,position=head
(qemu) qom-set /objects/fault1 queue all
(qemu) object_del fault1
(qemu) chardev-remove fault1-sink
```

- **`queue=` is named from the netdev's side.** `rx` is what the guest *sends*; `tx` is what
  is delivered *to* the guest; `all` is both. `queue` and `status` are read per frame, so
  `qom-set` takes effect at once.
- **One `null` chardev per filter.** QEMU refuses a second redirector on a chardev already in
  use. Remove the filter before its chardev (`Chardev '<id>' is busy` otherwise).
- **Replies:** success is an empty reply for `chardev-add`, `object_add`, `qom-set`,
  `object_del` and `chardev-remove`. A duplicate id is
  `attempt to add duplicate property '<id>' to object (type 'container')`; an unknown netdev
  is `Parameter 'netdev' expects a network backend id`; a missing object is
  `object '<id>' not found` or `Chardev '<id>' not found`.
- **Read the state with `info network`.** It lists each netdev's filters in chain order with
  every property (`position=`, `queue=`, `status=`), so one command reads every port at one
  instant.
- **Windows:** after `qom-set /objects/<id> status off` on a live `queue=all` redirector the
  monitor stopped answering new connections (QEMU 11.1.0, windows-latest, 3 of 3 runs).
  Lifting the drop with `object_del` worked. Prefer `object_del` there.[^fault]

## Per-NIC capture: `filter-dump`

```sh
TZ=UTC qemu-system-x86_64 … \
  -netdev dgram,id=net1,… \
  -device virtio-net-pci,netdev=net1,… \
  -object filter-dump,id=cap1,netdev=net1,file=/tmp/net1.pcap
```

Writes every frame that crosses that netdev to a libpcap file (Ethernet). Measured on
`dgram`, `listen`/`connect`, `mcast` and `user` netdevs on Linux and macOS, and on
`listen`/`connect` and `user` on Windows. Not checked on `stream` or `tap`.

- **Switch it at run time** with `qom-set /objects/cap1 status on|off`, or add and remove it
  with `object_add filter-dump,…` / `object_del cap1`. `queue=` works as for the
  redirector: `rx` holds the guest's outgoing frames.
- **The file is truncated when the filter is created**, `status=off` or not. A filter
  re-created on the next boot from the same argv erases the last capture: use a new file
  name per launch.
- **A NIC that is down (`set_link off`) captures nothing**, in either direction. Capture a
  silent member from its far end.
- **It shows what the NIC handed to the backend, not what arrived.** On a working `mcast`
  segment a member also captures its own frames coming back.
- **Filter order: the head is the wire side.** Frames to the guest walk the chain head to
  tail; frames from the guest walk it tail to head. `-object` filters exist before any
  `object_add`, which appends at the tail unless given `position=head`. So a boot-time
  `filter-dump` with a `position=head` blackhole added later records what the guest sent
  into an egress drop, and nothing of what an ingress drop stopped.
- **Run QEMU with `TZ=UTC`.** A record's time is the VM's virtual clock plus a start time
  taken from `mktime()` of the RTC's UTC date, so without it every timestamp is ahead by the
  host's standard-time UTC offset (8 h on a US Pacific host, summer or winter). `TZ=UTC`
  fixes this on Linux, macOS and Windows.
- **Pauses skew it anyway.** The virtual clock stops while the VM is paused, so every
  `stop`/`cont` (and a `-S` start) puts the timestamps behind host time by the pause, and
  `loadvm` rewinds them. Align captures from different VMs on frames they share, not on
  timestamps.
- **Cost is one `writev()` per frame** on QEMU's main loop: about 10 % of bulk throughput on
  Linux and Windows runners, more on macOS.[^dump]

## Pause and reset in place

| HMP | Effect |
|---|---|
| `stop` | vCPUs held. QEMU, the monitor and every NIC's carrier stay up: a peer sees a hung box, not a cable pull. |
| `cont` | Resumes. |
| `system_reset` | Cold-boots RouterOS in the same QEMU process: same PID, every socket link kept. Ready again in 12–23 s on KVM. |

- **The guest clock stops too** (KVM): uptime excludes the pause, and the clock falls behind
  by its length until NTP corrects it. No RouterOS reboot after pauses of 20–60 s.
- **macOS HVF, x86:** the first `stop` after a boot does not freeze guest time. On `cont`
  the guest sees the whole pause at once; 20 s or more made the kernel fail and RouterOS
  reboot in the same process (`kernel failure in previous boot`). Later pauses in that boot
  behaved like KVM. Not tested on Apple Silicon.
- **Backpressure reaches the peer.** The peer's NIC toward the paused VM stops transmitting
  once the socket buffer fills (about 100 frames on `dgram`, about 2 MB on TCP) and its
  guest drops at the queue. The backlog arrives within a second of `cont`.
- **The paused guest does not answer.** The monitor works and the QGA socket still accepts a
  connection, but a QGA call waits out its timeout.
- **A held guest stays held across a reset.** `system_reset` while stopped (or under `-S`)
  leaves it `paused (prelaunch)`; `cont` boots it.
- **`SIGSTOP` of QEMU is a different fault.** It also freezes the monitor and QGA, guest
  time jumps on `SIGCONT`, and with RouterOS's default `/system/watchdog watchdog-timer=yes`
  a 20 s `SIGSTOP` rebooted RouterOS.[^pause]

[^link]: quickchr [`qemu.instructions.md`](https://github.com/tikoci/quickchr/blob/092d1eef6c690087902abb4b39dd3a48db3b6732/.github/instructions/qemu.instructions.md) "`set_link` is one NIC, one end, one QEMU run" (QEMU 11.1.2, RouterOS 7.25.2, `test/integration/link-state.test.ts`) and "Impairing a link with QEMU netfilters" for the read-back. [tikoci/quickchr#334](https://github.com/tikoci/quickchr/issues/334).
[^fault]: quickchr `qemu.instructions.md` "Impairing a link with QEMU netfilters" and `test/lab/link-impairment/REPORT.md` (QEMU 11.1.2, KVM, CHR 7.25.2, `dgram` link; Windows: QEMU 11.1.0, TCG). [tikoci/quickchr#369](https://github.com/tikoci/quickchr/issues/369).
[^dump]: quickchr `qemu.instructions.md` "`filter-dump`: a pcap of one NIC" and [`test/lab/filter-dump/REPORT.md`](https://github.com/tikoci/quickchr/blob/092d1eef6c690087902abb4b39dd3a48db3b6732/test/lab/filter-dump/REPORT.md) (QEMU 11.1.2 Linux, 10.2.1 ubuntu-latest, 11.1.3 macos-latest, 11.1.0 windows-latest); filter order from `test/integration/link-fault.test.ts`. [tikoci/quickchr#338](https://github.com/tikoci/quickchr/issues/338).
[^pause]: quickchr `qemu.instructions.md` "Pausing a guest" (Linux/KVM, RouterOS 7.25.2, QEMU 11.1.2; HVF: Intel Mac, QEMU 11.1.1). [tikoci/quickchr#375](https://github.com/tikoci/quickchr/issues/375), [#377](https://github.com/tikoci/quickchr/issues/377), [#364](https://github.com/tikoci/quickchr/issues/364).
