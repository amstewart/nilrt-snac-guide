# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [Unreleased]


### Added

* Documented in Appendix 3 that mDNS discovery and `.local` hostnames do not work on a SNAC-configured target, and how to reach the target by IPv4 address instead. Appendix 1 now notes the limitation where it adds the device to NI Hardware Manager.
* Appendix 5 now includes the NILRT AIDE file integrity monitoring guide from nilrt-docs (`aide/aide.rst`, `next` branch commit `539b264`) verbatim. A new "AIDE Under SNAC" section describes what `nilrt-snac configure` and `nilrt-snac verify` do for AIDE. Appendix 1 lists the new `aide` module. (#59)
* Appendix 1 lists the `conflicts` module, which installs the `nilrt-snac-conflicts` package to keep opkg from installing packages that SNAC forbids.
* Appendix 1 tells users upgrading from an earlier `nilrt-snac` to remove any `niauth` line from `/etc/snac/snac.conf`, because `nilrt-snac` 4.0.0 removed that module and fails on unknown module names.


### Changed

* Updated NIST control disposition 3.14.6 "System Monitoring" from not applicable to user-implemented. NILRT includes the AIDE file integrity monitor, which `nilrt-snac verify` checks is installed and scheduled, and the system owner reviews its results. (#59)
* Appendixes 1 and 3 now state that SNAC blocks unencrypted HTTP in both directions by default, and that opkg must reach package feeds on other hosts over HTTPS. Offline feeds that NI Hardware Manager serves through its SSH connection to the device are not affected.
* Appendix 3 now includes the NILRT firewalld guide from nilrt-docs (`firewalld/firewalld.rst`, `next` branch commit `539b264`) verbatim, except for one link that it rewrites to the published nilrt-docs page, replacing the generic firewalld discussion. A new "SNAC Changes to the NILRT Firewall" section describes how SNAC differs from it, including how services declared in `/etc/ni/firewall/open.d` are reachable on both the public zone and the WireGuard tunnel under SNAC, and troubleshooting for the new `nilrt-snac verify` firewall checks.
* NIST control disposition 3.1.1 "Account Management" no longer says that SNAC implements the PAM authentication scheme. NILRT 27.0 uses PAM by default, and nilrt-snac 4.0.0 removed the `niauth` module; SNAC adds the PAM faillock and pwquality modules.
* NIST control disposition 3.13.6 "Network Communications – Deny by Default – Allow by Exception" now describes the nilrt-snac 4.0.0 firewall: outbound HTTP is blocked, services declared by installed NI software are open outside the WireGuard tunnel, and upgrading `ni-firewalld-servicedefs` reopens core NI services until `nilrt-snac configure` runs again.
* NIST control disposition 3.14.2 "Malicious Code Protection" now says that ClamAV comes from the NILRT package feeds and that SNAC does not install it. `nilrt-snac verify` checks ClamAV only when it is installed, and the system owner installs it and keeps its signatures up to date.
* NIST control disposition 3.4.8 "Authorized Software – Allow by Exception" now credits the `nilrt-snac-conflicts` package, which nilrt-snac 4.0.0 installs and verifies, and says that package feeds on other hosts must be served over HTTPS.
* NIST control disposition 3.4.6 "Least Functionality" now says that services declared by installed NI software are reachable outside the WireGuard tunnel under SNAC, and that system owners should review them.
* NIST control disposition 3.13.8 "Transmission and Storage Confidentiality" now says that the SNAC firewall blocks outbound HTTP, so package feeds on other hosts must be served over HTTPS.
* NIST control disposition 3.13.15 "Session Authenticity" now says that services declared by installed NI software are reachable outside the WireGuard tunnel, and that their session authenticity depends on their own protocols.
* NIST control disposition 3.14.1 "Flaw Remediation" now tells system owners to run `nilrt-snac verify` after installing updates, and to re-run `nilrt-snac configure` if upgrading `ni-firewalld-servicedefs` reopened core NI services. It also notes that a new major version of NI Linux RT requires a matching `nilrt-snac` release.
* NIST control disposition 3.3.4 "Response to Audit Logging Process Failures" now says that `nilrt-snac configure` sets the audit e-mail address from `--audit-email` and keeps a valid existing one. It also names the `auditd.conf` settings that choose auditd's response to logging failures, instead of `audit.rules`.
* NIST control disposition 3.3.8 "Protection of Audit Information" now credits the AIDE file integrity monitor, whose daily check covers the audit tools and the audit and logging configuration.
* NIST control disposition 3.4.3 "Configuration Change Control" now points system owners to `nilrt-snac verify` and the AIDE file integrity monitor for monitoring configuration changes.
* Updated NIST control disposition 3.12.3 "Continuous Monitoring" from not applicable to user-implemented. NILRT provides monitoring data through AIDE, `auditd` and `syslog-ng`, and `nilrt-snac verify` checks the SNAC configuration.
* Appendix 1 no longer says that SNAC uninstalls the legacy credentials database (NIAuth). NILRT 27.0 uses PAM by default, and the Access Control section now describes the PAM hardening that SNAC adds.
* Appendix 4 no longer says that SNAC uninstalls NIAuth. NILRT 27.0 does not integrate NIAuth with PAM, and SNAC blocks `ni-auth` versions before 27.1.0.
* The supported software list in Appendix 1 now requires NI Linux RT 27.0 or a later release of NI Linux RT 12.x, which `nilrt-snac` 4.0.0 requires.


### Security

* On targets configured with `nilrt-snac -v configure` by nilrt-snac 3.1.0 through 3.2.0, the `/var/log/nilrt-snac` logs contain the WireGuard private key, and the `adm` group can read them; replace the `wglv0` key pair on those targets, and remove or restrict the logs. nilrt-snac 4.0.0 no longer logs the key (ni/nilrt-snac#119).


## [3.2.0] - 2026-09-29

Document updates to represent changes that have gone into the SNAC v3.2.0 release (NILRT 11.7, LV 2026Q3).

Represents github changes through PR #47.


### Changed

* The Introduction section now references a single-source of truth Appendix 1 for the list of supported hardware and software. (#46)



## [3.1.1] - 2026-05-01

Document updates to represent changes that have gone into the SNAC v3.1.0 release (NILRT 11.4, LV 2026Q1).

Representing github changes through PR #45


### Changed

* Modified guidance to NIST control 3.1.4 "Separation of Duties" to include information about customizing sysapi daemon user permissions. (#45)


## [3.1.0] - 2026-01-05

Document updates to represent changes that have gone into the SNAC v3.1.0 release (NILRT 11.4, LV 2026Q1).

Representing github changes through PR #43.


### Added

* Added guidance on how to host network shared variables from LabVIEW over the wireguard connection. (#38)
* Added a new section to Appendix 1, describing how to use `snac.conf`. (#39)
* Added information to Appendix 1 about how SNAC configuration tool output is logged. (#40)
* Added Appendix 5 administrative guidance for using ClamAV on NILRT. (#41, #42)


## Changed

* Updated NIST control disposition 3.14.2. "Malicious Code Protection" from not-implemented to user-implemented, via the installation and configuration of `ClamAV`. (#41)


## [3.0.0] - 2025-09-18

Document updates to represent changes that have gone into the SNAC v3.0.0 release (NILRT 11.3, LV 2025Q4).

Representing github changes through PR #37.


### Added
* Added an explicit list of supported cRIO and sbRIO devices to Appendix 1. (#34, #35)

### Changed
* Disposition for NIST control 03.13.01 changes from 'Not Applicable' to 'Must be implemented by end user' to better reflect that end users should utilize the `firewalld` daemon to control boundary access to NILRT devices. (#33)
* Changed disposition for NIST control 03.08.07 Media Use to "Must be implemented by end user" to reflect that USBGuard is now provided in the NILRT package feeds and can be used by integrators to control USB peripheral connections to the device. (#36)

### Fixed
* Minor grammar, syntax, and style adjustments throughout. (#31, #32)
* Fixed an issue in the Appendix 2 wireguard configuration instructions where the Windows-side wireguard network interface would default to 'Public' firewall policies, blocking inbound traffic from the NILRT device. Added a step to the configuration instructions to set the network to 'Private'. (#37)


## [2.1.0] - 2025-06-24

Minor update to represent changes that have gone into the SNAC v2.1 release (NILRT 11.2, LV 2025Q3).

Representing github changes through PR 31.


### Added
* Added optional instructions giving guidance on using `cryptsetup` to encrypt non-runtime partitions. (#24)
* Added support for EAPOL authentication of systems using `wpa_supplicant`. (#27)
	* Upgraded 03.05.02 compliance to USER. (#27)

### Changed
* Updated the 03.13.08 solution. (#24)
* Changed the remote syslog configuration instructions to use UDP, instead of TCP. (#25)

### Fixed
* Fixed typographical errors in the firewall configuration instructions. (#26)
* Fixed a broken hyperlink in control 03.13.08. (#29)


## [2.0.0] - 2025-03-26

First github release based on the new documentation build process. Corresponds to nilrt-snac v2.0.0, LV 2025Q2, and NILRT 11.1.


### Added

* Created a Sphinx-based build system to create the SNAC configuration guide from code.
* Add section for Configuring Remote Logging (#7)
* Added an appendix (Appendix 4), which tracks LVRT feature support.
* Added control section for 03.06.05. (#21)


### Changed

* Changed supported hardware configuration utility from MAX to HWCU, to reflect future development strategies. (#12)
* Marked SNAC as supporting DAQmx on all harwdare platforms. (#12)
* Changed the document title to "NI Linux RT SNAC Configuration Guide". (#22)
* Removed warnings about the user losing the ability to update software when in SNAC mode, since that is now supported. (#22)
* Revised many descriptive sections to be more clear and reduce duplicate information. (#22)


### Fixed

* Corrected some incorrect requirement headers leftover from the draft-1 release of NIST 800-171r3. (#15, #16, #17, #18, #19, #20)
