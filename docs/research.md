# Research notes (as of 2026-12-02)

Findings from web research. Verify anything important before relying on it.

## Nepal networks

- Ncell plans to complete its 3G shutdown by the third week of December 2026. https://www.nepalitelecom.com/ncell-shut-down-3g-network
- Nepal Telecom (NTC) is shutting 3G, completing in fiscal year 2083/84. https://www.nepalitelecom.com/?p=104953
- Ncell plans to discontinue 2G completely by 2027. https://nepalitelecom.com/2g-users-in-nepal
- NTC says VoLTE handsets should support LTE Band 20 (800 MHz) and Band 3 (1800 MHz) and need an NT 4G SIM. https://www.ntc.net.np/faq
- NTC band checker by IMEI: https://www.ntc.net.np/nt-4g-lte-bands
- VoLTE penetration in Nepal was reported under 30%.

## How voice works on LTE

On 4G-only networks, voice is VoLTE. Carriers enable it per device model. NTC's FAQ requires a "VoLTE enabled handset" from its compatible list. It does not describe how a device gets added. Customer care: 1498.

## SMS on LTE (to verify by test)

Two paths: fallback to 2G/3G (CSFB), or SMS over IMS. If the device is not provisioned for IMS, only the fallback path works, and it disappears when 2G is shut down. Not yet verified for either Nepali carrier.

## GPS

Receive-only satellite positioning. No carrier involvement. Not blocked by carriers.

## Data

Ordinary IP. Raw TCP/UDP sockets, HTTP(S), MQTT via module AT commands. Expect carrier NAT, so the device must connect out to your server. You cannot telnet into it.
