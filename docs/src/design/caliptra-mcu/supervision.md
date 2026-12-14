# Supervision

This page says what the OpenPRoT runtime image for the Caliptra MCU does when
one of its processes fails, and why. The image is
[`product/caliptra_mcu/runtime/`](https://github.com/OpenPRoT/openprot/tree/main/product/caliptra_mcu/runtime).
Its processes are the services that carry MCTP over I3C: `i3c_server`,
`mctp_server` and `mctp_control`.

[MCI events and errors](./mci-events.md) covers what this page leaves out:
what the image does about a hardware error and about Caliptra's request for
an MCU reset.

## Requirements

The image is the firmware of a platform root of trust, and the SoC that
contains it depends on its services. The design follows from four
requirements:

1. A failure of any service is visible to the SoC.
2. The image does not run on with a service missing.
3. The SoC can tell which service failed and why.
4. No service is started again without a stated reason that it is safe.

## Policy: fail-stop

When a service fails, the image reports a fatal firmware error to the SoC and
stops. It starts no service again.

A stopped image is a state that the SoC can see and act on. An image that has
started a service again looks healthy, and the service may have lost state
that the security of the platform depends on, such as a session, a
measurement or a handle to a key. An image that runs on without the service
looks healthy too and does not answer.

caliptra-mcu-sw, the firmware for the same MCU that runs on Tock, has the
same kind of policy and reports less. Its boards give the kernel Tock's
`PanicFaultPolicy`, so a fault in any process panics the kernel. The panic
handler writes to the console and does not write to the MCI. The boards turn
the watchdog off before the kernel loop starts.

A later image may start a service again when both of these hold: the service
holds no security state, as a transport does, and each client of the service
calls it with a deadline. The second condition is needed because a client
that waits for a server which has ended is not told, and learns of it only
when its deadline passes.

## Failure model

A process can fail in six ways. The image detects four of them.

| Failure | Detected by | What follows |
|---|---|---|
| The process detects an error that it cannot handle | The process | It asks for a shutdown with the code of the error. |
| The process panics | The panic handler of the app | It asks for a shutdown with the line of the panic. |
| The process faults, for example on an access outside its memory | The supervisor | The kernel ends the process. The supervisor asks for a shutdown with the index of the process. |
| The process returns from its entry or exits | The supervisor | The supervisor asks for a shutdown with the index of the process. |
| The process stops making progress and does not end | Nothing | The image runs on. See [Watchdog](#watchdog). |
| The supervisor faults or stops making progress | Nothing | The image runs on without a supervisor. |

A syscall of the supervisor that fails is the first case: the supervisor asks
for a shutdown with the error.

## Mechanism

### The stop path

Every detected failure ends in the same function. A process asks the kernel
to shut down with the `debug_shutdown` syscall, and the kernel calls the
`shutdown` function of the image's target. In the runtime image that function
is `stop_after_shutdown` in
[`product/caliptra_mcu/fatal_stop.rs`](https://github.com/OpenPRoT/openprot/blob/main/product/caliptra_mcu/fatal_stop.rs).
It reads the name of the thread that made the syscall, turns interrupts off,
writes the details and then the code `0xf000_0002` to the MCI, stops the
watchdog and spins. With the watchdog stopped, its non-maskable interrupt
does not make the ROM start the image again and overwrite what the image
reported.

A process asks through the crate `util/shutdown`, which takes an error code
of `util/error`. The wrapper `userspace::syscall::debug_shutdown` of Pigweed
makes the same syscall and takes a `pw_status` code only.

### The services

Each service asks for a shutdown on an error that ends it. `i3c_server` and
`mctp_server` do so when their loop returns an error. `mctp_control` does so
when its endpoint ID is refused, when it cannot get a listener, and when a
receive fails. The sources of the three processes are in
[`product/caliptra_mcu/tests/mctp_i3c/`](https://github.com/OpenPRoT/openprot/tree/main/product/caliptra_mcu/tests/mctp_i3c),
and the images of the MCTP, SPDM and PLDM tests use them too. In those images
`shutdown` ends the test as failed.

### The supervisor

The kernel ends a process that faults and lets the others run on. It tells no
process of the image unless one waits for it. The `supervisor` process is the
one that waits. Its entry in
[`system.json5.tmpl`](https://github.com/OpenPRoT/openprot/blob/main/product/caliptra_mcu/runtime/system.json5.tmpl)
has a wait group and a `process` object for each service. It adds the three
objects to the wait group, waits without a deadline until one of the
processes can be joined, joins it, logs its name and how it ended, and asks
for a shutdown. The loop is the crate
[`services/supervisor/fail-stop`](https://github.com/OpenPRoT/openprot/tree/main/services/supervisor/fail-stop).

The supervisor keeps no state, serves no channel and maps no device, so it
has little that can fail. Its thread is at `Level25`, above every service, so
that it runs as soon as a service ends. It calls no service and no service
calls it, so the rule that a server is above its clients
([Thread priorities](../thread-priorities.md)) does not bind it.

The supervisor costs the image one process with 4 KiB of RAM and a 2 KiB
kernel stack. The kernel links into one region with its data and stacks, and
the new stack did not fit: the region grew from 64 KiB to 68 KiB, and the
region for the code of the services shrank from 192 KiB to 188 KiB.

### The panic handler

A process that panics does not end, so the supervisor does not see it.
Pigweed generates the entry point of a `multi_process_app`, and with it one
panic handler that the processes of the app share. The generated handler is
an empty loop. The patch
[`third_party/pigweed/multi_process_app_panic.patch`](https://github.com/OpenPRoT/openprot/blob/main/third_party/pigweed/multi_process_app_panic.patch)
makes it ask for a shutdown with the line of the panic before the loop.

The patch applies to every image of the repository that has a
`multi_process_app`. In an image whose target does not define `shutdown`, the
kernel's default runs, and it panics.

Firmware code must not have a panic path
([Coding Style](../../coding-style.md)), and the handler is the answer for a
path that is there all the same. The services of the runtime image have one
today: the app links `core::panicking::panic_bounds_check`.

## What the SoC sees

After a shutdown that a process asked for, the SoC reads the code
`0xf000_0002` in the `FW_ERROR_FATAL` register of the MCI and the details in
the eight words of `FW_EXTENDED_ERROR_INFO`. The registers keep their values
until the subsystem is reset.

| Words | Content |
|---|---|
| 0 | An error code of `util/error`, which says why the image stopped. |
| 1 to 4 | The first 16 bytes of the name of the thread that asked, in ASCII. The first byte is in the low byte of word 1. Zeros follow a shorter name. |
| 5 to 7 | 0 |

An error code of `util/error` has a module in its upper 16 bits, which reads
as two ASCII letters, and a value of the module in its lower 16 bits.

| Word 0 | Who asked | Value |
|---|---|---|
| `0x4b45_....` (`KE`) | A process that detected an error for which it has no code of its own, or the supervisor when one of its syscalls failed | The `pw_status` code of the error, 1 to 16. |
| `0x4d43_....` (`MC`) | `mctp_control` | The code of `services/mctp/control` for the error, for example a refused endpoint ID. |
| `0x5356_....` (`SV`) | The supervisor | A process that it watches ended. Bits 15 to 8: 1 if the process exited, 2 if it faulted or was terminated. Bits 7 to 0: the index of the process in the supervisor's list, where 0 is `i3c_server`, 1 is `mctp_server` and 2 is `mctp_control`. |
| `0x504e_....` (`PN`) | The panic handler of an app | The line of the panic in its source file: 0 if the panic has no location, and `0xffff` for a line above that. |

The names of the threads are `i3c_server_thread`, `mctp_server_thread`,
`mctp_control_thread` and `supervisor_thread`, and their first 16 bytes
differ.

Three examples:

| Failure | Word 0 | Words 1 to 4 as text |
|---|---|---|
| `mctp_server` faults | `0x5356_0201` | `supervisor_threa` |
| `mctp_server` panics at line 212 of a source file | `0x504e_00d4` | `mctp_server_thre` |
| The loop of `i3c_server` ends with `Unavailable` | `0x4b45_000e` | `i3c_server_threa` |

The details have these limits. A panic is reported with its line and not its
file, so the thread and the sources of the image narrow it down and may not
settle it. The loops of `i3c_server` and `mctp_server`, and two of the three
errors of `mctp_control`, have no codes of their own and are reported in the
module `KE`, where one value can have several causes. The log of the image
has the cause in every case, for a SoC that records the console.

## Watchdog

The watchdog does not detect a service that stops making progress. The ROM
starts the watchdog, and the kernel's bootstrap thread restarts it once a
second ([MCI events and errors](./mci-events.md#watchdog-and-non-maskable-interrupt)).
The restart depends on the kernel and its timer and on no service. A service
that waits forever, or that spins without keeping the bootstrap thread from
running, leaves the watchdog restarted.

This is the largest gap in the failure model and it is not decided how to
close it. The direction that fits the rest of the design is to make the
restart depend on the services: each service shows at an interval that it
makes progress, and the watchdog is restarted only while all of them do. The
open points are how a service that waits for a request shows progress, and
which process restarts the watchdog when the kernel no longer does.

## What the SoC does next

The image does not decide what follows a stop. It leaves the MCU stopped with
the code and the details in the MCI and the watchdog off, and it runs again
only after the SoC resets or power-cycles the subsystem.

What the SoC should do with `0xf000_0002` is not decided: reset the MCU,
start a recovery flow, or hold the platform. A failure that repeats on every
boot gives a loop of resets if the SoC resets without a limit, and the image
keeps no count of earlier stops that the SoC could use.

## Security considerations

Any process of the image can stop it, because `debug_shutdown` is open to
every process. A compromised service can therefore take the root of trust
down. The syscall is not limited to the processes that need it.

A failure that a peer can cause from outside the MCU, such as a packet that a
service does not handle, stops the root of trust for the whole platform. With
the fail-stop policy an error in the handling of input is a denial of
service. The restart exception of the policy would bound this for a transport
service and is not built.

Nothing about a failure survives a reset of the subsystem. A verifier cannot
tell a first boot from a boot that follows a stop, unless the SoC reads the
registers before it resets.

## Verification

| Test | What it checks |
|---|---|
| `//product/caliptra_mcu/tests/shutdown:shutdown_test` | An image with the `shutdown` function of the runtime image and one process, which asks for a shutdown. The test program reads the fatal code, the code of the process and the name of its thread from the MCI, then checks that the process does not run on and that the watchdog is stopped. |
| `//product/caliptra_mcu/tests/panic_stop:panic_stop_test` | The same image with one process, which panics. The test program reads the fatal code, the line of the panic and the name of the thread from the MCI, then checks that the watchdog is stopped. |
| `//product/caliptra_mcu/tests/fail_stop:fail_stop_test` | The same image with the loop of the supervisor and one process, which executes an illegal instruction. The test program reads the fatal code, the code of the supervisor and the name of its thread from the MCI, then checks that the process does not run on and that the watchdog is stopped. |
| `//product/caliptra_mcu/runtime:runtime_test` | The runtime image with the supervisor in it starts, answers an MCTP control request and handles the events of the MCI. |

The test programs run outside the MCU and read the MCI through the hardware
model of caliptra-mcu-sw. Each test has an `_emulator` and an `_fpga` target:

```bash
bazel test //product/caliptra_mcu/tests/shutdown:shutdown_test_emulator //product/caliptra_mcu/tests/panic_stop:panic_stop_test_emulator //product/caliptra_mcu/tests/fail_stop:fail_stop_test_emulator
bazel test --config=fpga //product/caliptra_mcu/tests/fail_stop:fail_stop_test_fpga
```

The tests have these limits:

- No test makes a service of the runtime image ask for a shutdown, panic,
  fault or exit. The three tests above run the same functions in images of
  their own.
- The fail-stop test makes a process fault. No test makes a supervised
  process exit.
- The emulator does not fault on an access of a process outside its memory,
  so the fail-stop test uses an illegal instruction. A fault on a missing
  memory mapping can be checked only on the FPGA.

## Open items

- Detection of a service that stops making progress
  ([Watchdog](#watchdog)).
- A supervisor that faults or stops making progress.
- The reaction of the SoC to `0xf000_0002`, and a limit on resets.
- Removal of the panic paths from the services.
- Codes of their own for the errors of `i3c_server` and `mctp_server`.
- A limit on which processes can ask for a shutdown.
- A record of a failure that survives a reset.
- Starting a transport service again, under the conditions of the policy.
