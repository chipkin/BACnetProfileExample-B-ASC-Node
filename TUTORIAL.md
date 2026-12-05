# Tutorial - extending and reviewing the B-ASC example (Node.js)

[README.md](README.md) says what this example *is*. This document is the *how*:
how to extend it into your own device, what each object type needs the
application to serve, who serves what for a representative object, how to
review the result for conformance, and what goes wrong when you get it subtly
right.

Read this once before you start changing `main.ts`. The most expensive mistake
in this example is silent, and the section it lives in is
[Add a second analog input](#add-a-second-analog-input).

- [Extending the example](#extending-the-example)
- [Add a second analog input](#add-a-second-analog-input)
- [What each object type needs you to serve](#what-each-object-type-needs-you-to-serve)
- [Who serves what: the application or the stack?](#who-serves-what-the-application-or-the-stack)
- [Reviewing your device](#reviewing-your-device)
- [Using this example as the base for a real product](#using-this-example-as-the-base-for-a-real-product)
- [Troubleshooting](#troubleshooting)

## Extending the example

The example is intentionally small so it's easy to change.

**Change a value or name** - edit the constants / callbacks in `main.ts` (e.g.
the setpoint range `ANALOG_OUTPUT_MIN_PRES_VALUE` / `ANALOG_OUTPUT_MAX_PRES_VALUE`,
`HEARTBEAT_SECONDS`, or the `"Bronze"` string in `GetPropertyCharacterString`).

**Drive real outputs instead of the simulation** - section 2 of `main.ts`
(`ActuatorSimulationTick()`) is the only code that acts on a command: it reads
each output's winning command with
`ResolvedCommand()` (cl. 19.2) and updates the feedback inputs. Replace its body
with code that drives your equipment and samples your feedback, on a timer or
another thread - never inside a `SetProperty*` callback. Delete
`ACTUATOR_FAULT_FILE_VARIABLE` and its environment-variable code: it is a test
hook, not something to ship.

**Report an output fault** - enable `Reliability` on the output and serve it
from `GetPropertyEnumerated`; the stack builds the FAULT bit of `Status_Flags`
from it (cl. 12.3.7). Once enabled, always answer it: a callback that declines
makes the stack substitute `0`, `no-fault-detected`, silently.

**Initiate something, and let DeviceCommunicationControl govern it** - the
heartbeat (section 6, `HeartbeatTick()`) is the pattern for anything your
controller sends on its own: call the `Send*` function and let the stack refuse
it while `disable-initiation` is in force (cl. 16.1.2). Do not keep a "DCC is
on" flag of your own - the stack already holds the state, its time duration and
its expiry, and a second copy is one that can disagree. Every unsolicited
message you add (a COV notification, an event notification, a WriteProperty to
another device) is governed the same way without extra code; each one also adds
a BIBB your device must claim, so check the profile before adding it.

**Require a password for DeviceCommunicationControl** - start the example with
`--dcc-password <string>` (or change `DEFAULT_DCC_PASSWORD` in `main.ts`); the
`DeviceCommunicationControl` callback then rejects a missing or wrong password
with `password-failure`. The comparison (`PasswordAccepted()`) is by length
first, then bytes - on the raw octets of the `password` Buffer, never on decoded
strings, because a BACnet CharacterString may legitimately contain an embedded
NUL. Do
not treat the password as a security boundary: it crosses the wire in
plaintext and is a guard against accidents, not an attacker.

**Change the device identity before you ship** - vendor ID, vendor name, model
name, description, firmware revision, device name and the DCC password are all
in the `CHANGE ALL OF THIS BEFORE YOU SHIP` block at the top of `main.ts`,
with a per-field note on each saying what to change it to. The device name
there is only the default: each unit takes its own with `--deviceName` at
start-up, as it takes its instance with `--deviceID`. That block is the
authoritative checklist; it is in the source rather than here so it cannot be
skipped by someone who only reads the code. The full checklist for a new device is
on bacnetstack.com:
[New-device checklist](https://bacnetstack.com/documentation/getting-started/new-device-checklist/).

### Add a second analog input

Read this whole recipe before starting — the last step is the one that is easy
to miss and the one BTL will fail you for.

> **Why there are four edits, not three — and why skipping one is SILENT.**
> Most of the `GetProperty*` callbacks match on **both** object type *and*
> instance (`objectInstance == ANALOG_INPUT_INSTANCE`), so a new instance falls
> through every one of them. `GetPropertyBool` is the exception: it matches on
> type only, so `Out_Of_Service` works for a new instance for free.
>
> Here is the part that matters, and it is the opposite of what most people
> assume: falling through a callback does **not** reliably produce an
> error. The stack errors only for the few properties it refuses to invent —
> `Present_Value`, `Number_Of_States`, `Relinquish_Default`, `Local_Date`,
> and `Local_Time`. (A Network Port's `APDU_Length` is generated by the stack for this device's BACnet/IP
> port, so it is never asked for.) For everything else it **silently substitutes a default**:
>
> | Property | If you forget to serve it | Loud? |
> |---|---|:--:|
> | `Present_Value` | Error (`read-access-denied`) | yes |
> | `Object_Name` | reads back as a made-up **`"Object <type>,<instance>"`**, e.g. `"Object 0,2"` | **no** |
> | `Units` | reads back as **`no-units` (95)** | **no** |
> | `Out_Of_Service` | served on type alone — works by accident | n/a |
>
> **Doesn't the `errorCode` out-parameter fix this?** Only if you use it, and
> only where it is right to. Each `GetProperty*` callback ends with a
> `errorCode` out-Buffer that the stack presets to `success` and reads only when
> you return `false`, so you *can* turn any decline into a chosen BACnet error.
> But ending every callback with `errorCode = unknown-property` breaks the
> device: the stack's decline-and-fabricate path is what answers required
> properties an application is not expected to serve — the Device's
> `Max_APDU_Length_Accepted`, `APDU_Timeout` and `Number_Of_APDU_Retries` among
> them. Name an error on the catch-all and those start failing instead of
> answering. Set `errorCode` only where *this device* knows the read is wrong;
> among the `GetProperty*` callbacks `main.ts` does it in exactly one place,
> `State_Text` with an out-of-range array index. (`DeviceCommunicationControl` is
> different: it names an error on every `false` return - see
> [Who serves what](#who-serves-what-the-application-or-the-stack) below.) The
> table above is still how the fall-through behaves, and the diff below is still
> what catches a missed step.
>
> It is worse than "wrong value": the object's `Property_List` **still advertises
> `Units` (117)**. So the object actively claims to have the property, and then
> answers with a default. Nothing on the wire says you forgot anything.
>
> So a half-added object does not look broken; it looks **healthy**: a placeholder
> name and the wrong units, which every scan tool renders as a perfectly good
> object. **"It scanned OK" is exactly the failure mode, not evidence against
> it.**

```ts
// 1) a new instance number (in §1 Configuration).
//    Naming: a second object of a type is "<Colour> 2" - so Analog Input 2 is
//    "Bronze 2", NOT a new colour. Each object TYPE owns one colour series-wide.
const ANALOG_INPUT_2_INSTANCE = 2; // "Bronze 2"
let g_analogInput2Value = 23.1; // its live value

// 2) add the object (in main(), next to the other BACnetStack_AddObject calls).
//    Check the return, like every other stack call in this file.
if (!BACnetStack_AddObject(g_deviceInstance, OBJECT_TYPE_ANALOG_INPUT, ANALOG_INPUT_2_INSTANCE)) {
    console.error("Error: Failed to add Analog Input 2 (Bronze 2).");
    process.exit(1);
}

// 3) serve its Present_Value + Object_Name:
//    GetPropertyReal:            AI/2 + Present_Value -> value.writeFloatLE(g_analogInput2Value, 0)
//    GetPropertyCharacterString: AI/2 + Object_Name    -> text("Bronze 2")

// 4) DO NOT SKIP: serve its Units, in GetPropertyEnumerated.
//    Units is a REQUIRED property of an Analog Input. The existing check reads
//    `objectInstance === ANALOG_INPUT_INSTANCE`, which is instance 1 - so
//    without this, Analog Input 2's Units silently reads back as no-units (95),
//    with no error (see the table above). The object is wrong, yet it appears
//    in the Object_List and its Present_Value reads back perfectly, so the
//    device looks healthy right up until BTL certification.
//    GetPropertyEnumerated: AI/2 + Units -> value.writeUInt32LE(ENGINEERING_UNITS_DEGREES_CELSIUS, 0)
```

Then re-run the README's Verify steps **against Analog Input 2**, not just Analog
Input 1 — read every required property and **diff it against Analog Input 1**.
Any property that comes back as an `"Object <type>,<instance>"` placeholder name,
`no-units`, or `0` where object 1
returns something real is a step you missed. Because the failure is silent (see
the table above), this diff is the only thing that catches it.

The same trap applies to a new **output**: `GetCommandable()` matches on exact
type + instance, so a new output instance falls through it and is silently
*not* commandable until you add it there and to the `outputs[]` table in
`main()`.

## What each object type needs you to serve

The application must serve every REQUIRED property the stack does not generate.
It differs per type — this is the checklist, so you do not have to infer it:

| Object type | You must serve | Plus |
|---|---|---|
| Analog Input | `Present_Value` (Real), `Object_Name`, `Units` | — |
| Binary Input | `Present_Value` (Enumerated), `Object_Name` | `Polarity` |
| Multi-State Input | `Present_Value` (Unsigned), `Object_Name` | `Number_Of_States` |
| Analog Output | `Object_Name`, `Units`, `Relinquish_Default` | commandable slots (`Priority_Array`) |
| Binary Output | `Object_Name`, `Polarity`, `Relinquish_Default` | commandable slots (`Priority_Array`) |
| Multi-State Output | `Object_Name`, `Number_Of_States`, `Relinquish_Default` | commandable slots (`Priority_Array`) |
| Network Port (BACnet/IP) | `Object_Name`, `IP_Address` and `IP_Subnet_Mask` (Octet String, 4 octets), `BACnet_IP_UDP_Port` (Unsigned) | `BACnet_IP_Mode` (Enumerated), `IP_Default_Gateway`, `Reference_Port` |

`Out_Of_Service` (Boolean) is required on all of them, and served on type alone.
`Reliability` (Enumerated), once you enable it on an object, must always be
answered - Analog Output 1 serves it here.
The Network Port is the object people most often get wrong: the stack cannot know
the host's IP address, so the port reports only the addressing your callbacks
serve, and the stack builds the port's `MAC_Address` from `IP_Address` and
`BACnet_IP_UDP_Port`. See
[Network Port](https://bacnetstack.com/documentation/data-links/bacnet-ip/network-port/)
on bacnetstack.com.

An output's `Present_Value` is **not** served directly by a `GetProperty*`
callback - the stack computes it from the `Priority_Array` slots your typed
getters (`GetPropertyReal`/`GetPropertyEnumerated`/`GetPropertyUnsignedInteger`)
and `GetPropertyBool` (which slot is null) return. See the `Commandable` struct
and `GetCommandable()` in `main.ts`.

## Who serves what: the application or the stack?

The single most common question when reading this file is "who answers this
property?" For Analog Input 1, the whole picture:

| Property | Served by | How |
|---|---|---|
| `Object_Identifier` | **stack** | generated from the object you added |
| `Object_Type` | **stack** | generated |
| `Object_List` | **stack** | generated (Device object) |
| `Property_List` | **stack** | generated |
| `Status_Flags` | **stack** | generated (on Analog Output 1, FAULT comes from its `Reliability`) |
| `Event_State` | **stack**, sort of | no intrinsic alarming here, so nothing serves it — it reads `normal` only because `normal` is the enumeration's zero value and the stack substitutes a datatype default. Correct by coincidence, not design. |
| `Out_Of_Service` | **you** | `GetPropertyBool` — matched on object **type only** |
| `Present_Value` | **you** | `GetPropertyReal` |
| `Object_Name` | **you** | `GetPropertyCharacterString` |
| `Units` | **you** | `GetPropertyEnumerated` |

For Analog Output 1 ("Chartreuse"), the commandable object, the picture is
different - the stack, not the app, resolves `Present_Value`:

| Property | Served by | How |
|---|---|---|
| `Present_Value` | **stack** | computed from the highest-priority non-null `Priority_Array` slot, or `Relinquish_Default` if every slot is null |
| `Priority_Array` | **you**, per slot | `GetPropertyReal` (the slot's value) + `GetPropertyBool` (whether the slot is null) |
| `Relinquish_Default` | **you** | `GetPropertyReal` |
| `Current_Command_Priority` | **stack** | computed |
| `Units` | **you** | `GetPropertyEnumerated` |

And for `DeviceCommunicationControl` (not a property, but the callback this
profile adds): the stack owns the actual enable/disable state machine and the
optional re-enable timer. The `DeviceCommunicationControl` callback in
`main.ts` only checks the password (`PasswordAccepted()`) and logs what was
asked - it does not implement the communication gating itself. See the README's
[DeviceCommunicationControl section](README.md#devicecommunicationcontrol-dm-dcc-b)
for the deprecated-`disable` rejection and the `errorCode` contract: set
`errorCode` on every `false` return. If you leave it unset, the client gets
`security` / `password-failure`; the stack sends
`optional-functionality-not-supported` and `service-request-denied` as `services`
errors, and any other code as `security` / `password-failure`. The `SetProperty*`
callbacks fall back to `write-access-denied` instead.

Every object, not just these, is in [docs/PICS.md](docs/PICS.md).

Going beyond this (COV, alarms, scheduling) means implementing a richer profile
- see the series table in [README.md](README.md).

## Reviewing your device

After you have changed anything, review it against the conformance statement
rather than against "it looked fine in the explorer":

1. Regenerate [docs/PICS.md](docs/PICS.md) after editing `docs/objects.json`
   (see [Keeping the PICS honest](#keeping-the-pics-honest) below). A ⚠ row is a
   required property nothing serves.
2. Read **every** property listed for **every** object with a BACnet client, and
   compare the value against the PICS. `tests/run_wire_tests.py` reads them all
   and fails on any that does not return a value (README "Wire Tests") - keep it
   passing, then check the values yourself. An `"Object <type>,<instance>"` placeholder name, `no-units` and `0` are the
   three shapes a missed callback takes.
3. Diff a new object of a type against the existing one of that type. Anything
   that differs and shouldn't is a callback that matched on instance.
4. **Command an output** - WriteProperty a commandable output's `Present_Value`
   at a priority, re-read `Present_Value` and `Priority_Array[priority]`, then
   write `NULL` to relinquish and confirm it falls back to
   `Relinquish_Default`. Confirm a write to a read-only *input*, or an
   out-of-range value, is rejected.
5. **Exercise DeviceCommunicationControl** - send `disable-initiation`, confirm
   the device SimpleACKs, the 5 s I-Am heartbeat stops, and it keeps answering
   reads; send `enable` and confirm the heartbeat resumes;
   send the deprecated plain `disable` and confirm it is rejected with
   `service-request-denied`; restart with `--dcc-password <string>`, send a wrong
   password and confirm `password-failure`.

### Keeping the PICS honest

`docs/PICS.md` is partly generated. `docs/objects.json` describes each object and
who serves which property; a tool in the example-series repository regenerates
the object tables from it and the stack's own property data:

```bash
python tools/gen-objects-properties.py BACnetProfileExample-B-ASC-Node            # rewrite
python tools/gen-objects-properties.py BACnetProfileExample-B-ASC-Node --check    # fail if stale
```

(That tool lives in the example-series repository, not in this one. If you only
have this repository, edit the generated block by hand and keep it matching the
callbacks in `main.ts`.)

When you add an object or a property to `main.ts`, update `docs/objects.json`
in the same change and regenerate. The `app` list is what the callbacks serve;
`accepted` is for a required property you deliberately leave to the stack's
default, and each one needs a justification. Anything required, not in `app` and
not in `accepted`, comes out as a ⚠ row - that is a defect, not a feature.

## Using this example as the base for a real product

This repository is self-contained: clone it (with the submodule) and build,
then copy what you need into your product. The example source code is
dedicated to the public domain under [CC0-1.0](LICENSE) - use it for anything,
no attribution required. The CAS BACnet Stack is a separate, commercially
licensed product and is not covered by CC0.

### What to copy, what to rewrite

`common/` is written for a **console demo**, not for a product. Copy it to get started, then
expect to replace these before you ship:

| In `common/` | Why it is not production code | What a product does instead |
|---|---|---|
| `console.log` on every RX/TX in the transport callbacks (`CASExampleHelper.ts`) | Console I/O on the BACnet hot path - slow, and noise once the device is real | Log to your own logger at debug level, or drop it |
| The keyboard loop (`h`/`q`/arrows) | There is no console on an embedded device | Delete it; drive values from your real I/O |
| `GetLocalIPv4()` picking the first non-loopback adapter | A guess; wrong on multi-homed hardware | Bind the interface your product is configured for |
| `SimpleUDP` | Minimal demo socket with an unbounded receive queue | Your platform's networking stack |
| `PrintVersion` / `--help` / `--port` / `--deviceID` | Demo ergonomics | Your own configuration mechanism |

What you *should* keep the shape of: the three transport/time callbacks
(`RegisterCommonCallbacks`) and
the `LoadBACnetFunctions()` call at the top of `main()`.

### Calling `BACnetStack_Tick()` in a real product

The example runs `Tick()` (drained until it returns false) from a 10 ms timer and again as soon as a datagram arrives - Node's event loop must stay free, so there is no `while()` loop. What the stack actually requires:

- **Call it regularly.** Every timer the stack owns - APDU retries/timeouts, COV lifetimes,
  DCC durations, Schedule/Trend evaluation - advances only inside `Tick()`. A gap means late
  or missed BACnet behaviour, not a crash. Every ~10 ms is comfortable; do not let it drift
  into hundreds of milliseconds. This matters more in this example than in B-SS/B-SA: the
  DCC re-enable timer only advances inside `Tick()` too, so a starved loop also delays a
  device coming back out of `disable-initiation` on its own.
- **It is not free-running.** It does the work available and returns; it does not block.
- **Single-threaded contract.** The stack contains **no locking of any kind** (no mutexes, no
  atomics - grep it), and `Tick()` invokes your property callbacks on the calling thread,
  synchronously, before it returns. So: call `Tick()` from exactly one thread, never
  concurrently from two, and do not call any other `BACnetStack_*` function from a different
  thread. If your application is multi-threaded, own the stack from one task and marshal work
  to it (a queue your callbacks read from is the usual shape).
- **Never block inside a callback.** A callback that waits on slow I/O stalls `Tick()`, and
  with it every timer above. Serve cached values and do the slow work elsewhere (`main.ts`
  says the same at each `GetProperty*` callback).

## Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| On start-up the console shows an `RX ... I-Am` line right after the device's own `TX ... I-Am` | **Expected.** The device hears its own broadcast I-Am - any BACnet/IP device that listens for broadcasts does. The stack ignores it. (This example builds the stack's production addon, which has no debug logging; a test-tool build of the addon also prints the stack's own `Error:` lines for it.) |
| `npm install` fails with `gyp ERR! find VS unknown version "undefined"` on Windows | npm builds the addon with the node-gyp it bundles; node-gyp 11 does not recognise Visual Studio 2026. Node 24.21's own npm (11.19, node-gyp 12) does - do not downgrade npm. Visual Studio 2022 Build Tools with the "Desktop development with C++" workload also works. |
| `npm install` fails to find a C++ compiler on Linux/macOS | Install a C++17 toolchain first: `sudo apt install build-essential python3 git` (Debian/Ubuntu) or `xcode-select --install` (macOS). |
| First `npm install` seems stuck for minutes | Normal - node-gyp is compiling the whole stack into a native addon. Only the first install (or one after `submodules/cas-bacnet-stack` changes) is slow. |
| `Cannot find module '@chipkin/cas-bacnet-stack'` (or `Cannot find module 'node-addon-api'` during `npm install`) | The npm workspace link (`node_modules/@chipkin/cas-bacnet-stack`) is missing or stale - often left over from a different clone path. Delete `node_modules/` and `package-lock.json` changes, then run `npm install` again from this repository's root so npm relinks the workspace. |
| App prints *"Failed to bind UDP port 47808"* | Another BACnet program is already using 47808. Stop it, or run with `--port <n>`. |
| Client sends Who-Is but sees no I-Am | Firewall is blocking UDP 47808, or the client and device are on different subnets (Who-Is is a broadcast). Allow the port; test on the same subnet first. |
| DeviceCommunicationControl `disable` returns an error | Expected. The plain `disable` value is deprecated at Protocol_Revision >= 20; use `disable-initiation` instead. |
| WriteProperty to an object is rejected | Write to the **output** objects (Chartreuse, Fuchsia, Indigo), not the inputs (inputs are read-only sensors), and keep the value in range. |
| The device starts and prints `TX ... (broadcast)`, but no client ever sees it | Check the IP in that `TX` line against the subnet your BACnet client is on. The example picks the interface that carries the default route (`DiscoverPrimaryIPv4()` in `common/`); on a machine with a VPN or no default route that may not be the subnet your client is on. There is no `--interface` option. |
| Replies show an unexpected device instance or vendor | Another BACnet device is already answering on this host/port. On Linux/macOS two processes can share the port and both reply; on Windows `common/SimpleUDP.ts` binds without `SO_REUSEADDR`, so this shows up as a bind failure instead. Stop the other device, or use `--port`. |
| `Cannot find module ... dist/main.js` | Build first: `npm run build` (compiles `main.ts` to `dist/`). |
