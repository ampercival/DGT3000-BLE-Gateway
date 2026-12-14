# Changelog

All notable changes to this project will be documented in this file.

## [0.6f2] - 2026-12-13 (fork)

### Changed: Bluetooth disconnect no longer ends the game
- A Bluetooth disconnect no longer powers off the clock or reboots the gateway. The clock stays under central control with its times, and the client can reconnect. Commands queued by the old client are dropped, and stale events and responses are flushed when a new client connects.

### Fixed
- **Bluetooth callbacks used the clock connection from the wrong task**: connect/disconnect callbacks wrote to the clock and tore down its I2C drivers while the I2C task could be using them. They now only flag the change, and the I2C task does all clock I/O.

## [0.6f1] - 2026-12-13 (fork)

### Fixed: connecting to the clock through the jack
- **Clock never detected after a failed first attempt**: each retry rebuilt the I2C drivers but kept the cached listen address, so the new I2C slave was never started. The wake-up hello and time/button messages were then lost, so a clock plugged in after power-up (or switched on) could never be woken up. The drivers are now set up once, and the cached address is reset whenever the slave is recreated.
- **Collisions with the clock's own traffic**: the gateway now waits for both lines to be idle before sending, like the original DGTPi driver.
- **Stuck bus when the jack is inserted**: inserting a TS jack briefly shorts the lines. If the bus stays low, the gateway now clocks it free and restarts both I2C peripherals.
- **Configuration ignored the clock's answer**: the ACK status byte is now checked. The handshake follows the DGTPi driver: mode 25 → (negative ACK) Set Central Control → retry, (no answer) wake-up → retry.
- **Lost ACKs**: the reply flags were cleared after sending, so a fast ACK could be thrown away.
- **Failed I2C restarts left the gateway stuck**: if the I2C listener or master fails to (re)start (in `begin()`, an address switch, or bus recovery), the driver now marks itself uninitialized. The next retry then rebuilds both peripherals instead of reusing a dead one.
- **ACK command and status could be read from different replies**: the receive callback now publishes them together in one atomic value.
- **Unplug not detected**: if the clock is silent for 3 s, the gateway probes its address. After 2 failed probes it reconnects, keeping the clock's time.

### Changed
- `platformio.ini`: platform pinned to `espressif32@6.12.0` (Arduino core 2.0.17). With an unpinned platform, the project no longer compiles (Arduino 3.x removed `ledcSetup`).

## [0.6beta] - 2026-04-20

### ⚠️ Protocol Update
- **BLE Protocol Version 1.1**: Major update to the communication protocol required to fix an issue with clock initialization. Clients must be updated to support this version.

### Fixed
- **Clock Mode 0 Resets**: Fixed a critical bug where the clock times were reset to zero when starting (`run`) if the modes were set to 0. This was caused by the gateway overwriting clock values before synchronization was complete. The fix ensures internal states are updated immediately upon `set_time` or `set_and_run`.

### Changed
- **LED Visual Feedback**: The DGT3000 connection status LED now uses **fast blinking orange** (instead of blue) to clearly indicate the gateway is waiting for a clock connection.
- **Test Client**: Updated `dgt3000_ble_client.py` to support and enforce protocol version `1.1`.
- **Version Bumps**: Gateway app version moved to `0.6beta` and DGT3000 library to `1.0.1`.

### Added
- Created this `CHANGELOG.md` to track project evolution.
