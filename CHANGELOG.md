# Changelog

All notable changes to the SIO06 Vehicle Wakeup Unit firmware (`fw-sio06-01-02-default`) are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2.3.0] - 2026-11-30

Release candidates: 2.3.0-rc.1 to 2.3.0-rc.7.

### Added

- Heartbeat observer: watches a heartbeat signal and switches the relays according to a configurable action
  sequence when the heartbeat times out.
  - New parameter `hbeat_wd_s`: heartbeat timeout in seconds (5 to 86400). Empty = deactivated (default).
  - New parameter `hbeat_action`: up to 8 steps in the form `<delay_ms>:<r1state>:<r2state>`, separated by `;`,
    e.g. `1000:on:on;2000:off:on`. The observer stays deactivated if no valid action is configured.
  - New metrics `wd_state` and `wd_time_since_last_trigger_us`.
- TLS 1.3 support for the HTTPS REST API (#33).
- Loadable factory defaults for the TLS certificate, TLS key and REST API password (#35).
- REST API endpoint `/coredump` and console command `force-coredump`.
- Console command `purge_nvs`.
- Support for SIO06 board revision 3 (IOUB3-03): the hardware ID is read from three new HWID pins.
  Revisions 1 and 2 are still detected as before.

### Changed

- ESP-IDF updated to v5.5.4 (Ci4Rail patched version).
- io4edge library updated from `esp_idf_v5_1.1.2` to `esp_idf_v5_2.0.0`.
- Task watchdog timeout increased from 6 s to 30 s (#32).
- HTTPS REST API server is supervised by the task watchdog (#47).
- HTTPS REST API server is hardened against slow and flooding clients:
  - TLS handshakes are aborted after 10 s.
  - A connection that blocks the server for 15 s in socket I/O is closed.
  - Under a flood of TLS handshakes, lower priority tasks still get CPU time.
  - Failed logins are still answered after 3 s, but no longer block the server meanwhile.
- The TLS certificate and key are validated as a pair at startup. If the custom pair is missing, malformed or
  mismatched, the factory pair is used, then the built-in pair. Certificate and key from different sources are
  no longer mixed.
- W5500 Ethernet controller resets (e.g. caused by EMC/ESD events) are now detected by polling the controller
  every 500 ms. The device restarts after three failed checks in a row.
- Maximum number of sockets increased from 11 to 14.
- Core dump check at boot disabled, to avoid RTC watchdog resets while encrypted core dumps are validated (#53).

### Fixed

- Device restarted when the Ethernet link was lost (#41).
- Logging connection stopped working after a port scan (e.g. nmap).
- Possible memory leaks in the REST API (GET of global parameters, PUT `/repl`, low-memory error paths).
- Null pointer dereference in the AMC131M0x ADC driver.
- Metric `number_packets_received{type="lost"}` was incremented by 1 per gap in the TRDP sequence counter
  instead of by the number of lost packets.
- Metric `number_packets_received{type="seq_old"}` never counted delayed (old) TRDP packets.

## [2.2.2] - 2025-11-26

Baseline for this changelog.
