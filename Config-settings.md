A brainstorm of possible config settings.  Eventually these will be more organized as they are implemented.


Capture attributes:
 * Registration:
   * Organizational name (optional)   [Account id]
   * Owner / device name
   * Hostname (pre-populate)
 * Endpoint settings:
   * HTTP(S) endpoint URL
   * HTTP Event Collector Token
   * Security & Certs
   * Proxy settings  (For reporting test results)
  * Network Interfaces
    * All / Wired / Wireless / Specific interface name(s) / First-Random (default);   Eventually a drop-down will be very helpful here.
    * Proxy settings
  * Information to collect  (*long-term*)
    * Error reporting
    * Network card info (NIC drivers and versions)
    * Basic OS info
    * Geo location (Captured live fro GPS device; different than statically derived from IP, which is automatic.)
 * Scheduling
   * Period/Frequency:  Default to daily
   * Variation:  default to 10 mins
   * Back-off mode
  * Wifi-blacklist:  Don't run speedtests on metered-WiFi networks.

