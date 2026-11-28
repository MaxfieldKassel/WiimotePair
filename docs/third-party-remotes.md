# Third-party Wii Remotes on macOS 27

Why a third-party Wii Remote (Techken, address `0C:FC:83:BA:94:B4`, Airoha
chip) cannot pair on macOS 27.0.1 (26A434), Mac16,12, while a genuine Nintendo
RVL-CNT-01 (`E8:4E:CE:99:C1:75`) pairs on the first attempt.

**The cause is a bug in macOS, and WiimotePair cannot work around it.** The
investigation is finished; the reasoning and the evidence are below so the
conclusion can be rechecked on another macOS version.

## How pairing works now

- IOBluetooth runs on top of CoreBluetooth. The app hooks
  `-[CBPairingAgent handlePairingRequested:]` and replies with
  `-[IOBluetoothCoreBluetoothCoordinator pairPeer:forType:withKey:]` using
  pairing type 6 (PIN code) and the PIN as a little-endian `NSNumber`
  (`src/private_api.rs`).
- The PIN is a Bluetooth address in reverse byte order: the Mac's for the
  SYNC button, the remote's own for 1+2 (`src/pairer.rs`). Retries alternate
  between the two.
- `scripts/debug-pairing.sh` (or `nix run .#debug`) runs the app while
  recording the Bluetooth logs, and puts `WiimotePair.log` and `bt.log` in a
  folder on the Desktop.

## The cause

bluetoothd stores the PIN in the keychain before giving it to the controller,
but only for devices whose SDP record advertises a **Serial Port (SPP)**
service. The keychain write converts the PIN to a `CFString` as UTF-8, and the
PIN is a Bluetooth address, which is arbitrary binary and usually not valid
UTF-8. The conversion fails, and bluetoothd treats that as a fatal pairing
error:

```
Setting pincode <private> for device 0C:FC:83:BA:94:B4
Unexpected pincode length of 6                            (Server.Security, Error)
Pairing failure reported for device 0C:FC:83:BA:94:B4      (~4 ms later)
pairingComplete result:151
```

The message is misleading: the length is fine, and nothing about it is
unexpected. It is simply what bluetoothd logs when the keychain write returns
an error.

The Techken remote advertises SPP; the genuine remote does not, so it skips the
keychain entirely and pairs with the *same PIN bytes*. The PIN is not the
problem, and neither is the remote's vendor ID — both remotes report
`deviceIDStatus 1 pid 0x306 isAppleBluetooth 0`.

### Verified in the code

From `/usr/sbin/bluetoothd` on macOS 27.0.1 (26A434). Extract the slice and
disassemble (addresses are from this build and will move):

```sh
lipo -thin arm64e /usr/sbin/bluetoothd -output bt_arm64e
lldb -b -o "disassemble -a 0x1006de340" ./bt_arm64e
```

1. `0x1006de340` logs `Setting pincode %s for device %{public}s`, then gates the
   keychain write on `0x100522c9c(device)`, which is
   `(supportedServiceMask >> 21) & 1` (the mask is accumulated by
   `0x10051b694`). When the bit is clear it calls `0x1006edca4` directly, which
   is the path that works. When it is set it calls the keychain writer first and
   fails the attempt if that fails.
2. Bit 21 is **SerialPort**. The bit-to-name table is at `__cstring`
   `0x100955619`: `HFP, PhoneBook, GPS, AVRCP, A2DP, HID, Sensor, WirelessiAP,
   NetSharing, MAP, Passthrough, Gaming, NetworkConsumer, Braille,
   PassiveMultiStream, LEGATT, LEA, WirelessiAPSink, CarPlay, AACP, GATT,
   SerialPort, BLE, ACL, SCO, LECA, RSSI, TxPower, TxPowerMax`. It reproduces
   this Mac's `system_profiler SPBluetoothDataType` controller line exactly:
   `0x1390039 < HFP AVRCP A2DP HID LEA AACP GATT SerialPort SCO >`.
3. The keychain writer is `0x100466038`. It calls `BTKCSetData` and, if that
   returns non-zero, logs `Unexpected pincode length of %lu` (outlined logger
   `0x10088ba28`, which prints `std::string::size()`) and returns 159.
4. `BTKCSetData` is `0x100381054`. At +128 it calls
   `CFStringCreateWithCString(alloc, pin, 0x08000100)` —
   `kCFStringEncodingUTF8` — and returns `-65001` when that returns NULL.
5. The PIN object is `{ uint8_t bytes[16]; uint8_t length; }`. The string handed
   to `CFStringCreateWithCString` is a plain `memmove` of `bytes[0..length]`
   (`0x1006ebd0c`), so it is exactly the bytes the remote requires.

### Verified in the logs

Both remotes produce an identical sequence at discovery except for one line.
All 13 discoveries of the Techken said `BT_DEVICE_CAPABILITY_SUPPORTED` (65
such lines in that run); all 5 of the genuine remote said `not supported`, and
the genuine remote's run contains no `BT_DEVICE_CAPABILITY_SUPPORTED` line at
all:

```
[Server.Core]       Discovered device 0C:FC:83:BA:94:B4
[Server.Core]       SDP attribute 0x0004 has been found
[Server.Core]       Updating HID Device Types
[Server.SerialPort] Serial Port::updateServiceCapability BT_DEVICE_CAPABILITY_SUPPORTED
[Server.Core]       SDP record cache size 786 with 3 services
```

```
[Server.Core]       Discovered device E8:4E:CE:99:C1:75
[Server.Core]       SDP attribute 0x0004 has been found
[Server.Core]       Updating HID Device Types
[Server.SerialPort] Serial Port::updateServiceCapability not supported
[Server.Core]       SDP record cache size 818 with 3 services
```

Both remotes have three SDP services, so the count does not distinguish them.
To reproduce, run `nix run .#debug`, press SYNC on a remote, and grep `bt.log`
for `updateServiceCapability`.

## Why there is no workaround

- **The PIN cannot be changed.** It is the reversed address of the Mac (SYNC) or
  of the remote (1+2), and the keychain sees those exact bytes.
- **The PIN's type does not matter.** Passing it as an `NSString` or `NSData`
  instead of an `NSNumber` cannot help: bluetoothd reduces every type to the
  same 16-byte array, and the keychain string is a `memmove` of it.
- **The SerialPort bit cannot be cleared.** bluetoothd exposes
  `handleBTDeviceGetSupportedServicesMsg` but no setter; there is no
  `SetSupportedServices` message among its XPC handlers.
- **Pairing before the SDP query is not possible.** The capability is set both
  at discovery and again during the SDP query that pairing itself performs,
  before the PIN code request. In the Techken logs it is set again at
  18:14:19.2xx, after pairing started at 18:14:18.82.
- **Security enforcement cannot be turned off.** bluetoothd logs
  `running UUID 0x1124 has security level 2 and enforcing` for these remotes.
  The only related path is a user-consent prompt for "low security" devices, not
  a bypass.

## Whether a remote pairs depends on the addresses

A third-party remote pairs only if its PIN bytes happen to be valid UTF-8, so
the same remote can work on one Mac and not another. That is worth knowing
before chasing a report that contradicts this document.

- SYNC uses the Mac's address reversed. This Mac is `2C:CA:16:3C:BD:C9`, so the
  PIN is `C9 BD 3C 16 CA 2C`, which is invalid at `CA 2C`.
- 1+2 uses the remote's address reversed: `B4 94 BA 83 FC 0C`, invalid at the
  first byte.

The exact condition is that the PIN *up to its first `0x00` byte* must decode as
UTF-8, since `CFStringCreateWithCString` takes a NUL-terminated string. A PIN
starting with `0x00` is therefore an empty, valid string. About 3.6% of random
six-byte PINs pass.

So a remote with SPP can pair over SYNC on a Mac with a lucky address, and over
1+2 if its own address is lucky — and the 1+2 case is a property of the remote
alone, so a remote that fails 1+2 fails it on every Mac. Both of these follow
from the code and have not been tested.

## Ruled out earlier

- Other pairing types (0 to 8): only 6 makes bluetoothd use the PIN.
- Reply timing (immediately, or 20 ms after the request): no difference.
- `-[IOBluetoothHostController BluetoothHCIPINCodeRequestReply:inPINCodeLength:inPINCode:]`:
  returns 0 but does nothing; bluetoothd times out after 30 s (result 161).
- Dolphin's Bluetooth passthrough with the built-in Bluetooth: it needs a USB
  Bluetooth adapter that libusb can claim, and the built-in controller is not
  one.
- Confirming the failure with an HCI capture in PacketLogger. The code path
  above is stronger evidence than observing the negative reply, so this is no
  longer worth doing.

## If this is picked up again

The remaining idea is to stop using `IOBluetoothDevicePair` and drive the
connection directly: put the remote in 1+2 mode and open L2CAP channels to PSM
0x11 and then 0x13 with
`-[IOBluetoothDevice openL2CAPChannelSync:withPSM:delegate:]`. This was reported
broken on macOS 12 (https://github.com/WiiController/WiiController/issues/16),
and it probably hits the same PIN request, since bluetoothd enforces security on
UUID 0x1124 regardless of who opens the channel. If it does connect, Dolphin
still would not see the remote — it only uses remotes macOS has connected as HID
devices — so the app would also have to expose it as a virtual HID device, as
https://github.com/gdemontalivet/wiimacmote does.

Otherwise this needs a fix from Apple: bluetoothd should store the PIN as bytes
rather than a UTF-8 string, or not fail pairing when the keychain write fails.

Genuine Wii Remotes must keep pairing on the first attempt (SYNC PIN through the
pairing agent), so test any change with one as well.
