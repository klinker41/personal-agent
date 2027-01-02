---
topic: matter-google-home
category: knowledge
tags: [knowledge, matter-google-home]
updated_at: 2027-01-02T07:01:02.148099+00:00
confidence: 0.95
---

# Knowledge: Matter-Google-Home

- Airthings' cloud "Works with Google" integration only exposes basic
climate/air quality for voice queries and does not expose radon readings or
thresholds as Google Home automation starters; a virtual Matter switch
(`OnOffPlugInUnitDevice`) or contact sensor (`ContactSensorDevice`) with
hysteresis polling the Airthings API is a reliable workaround.
- Place virtual Matter `OnOffPlugInUnitDevice` triggers in a dedicated "Sensors"
room in Google Home so broad room voice commands (e.g., "turn off the basement")
do not accidentally toggle them.
- Custom Matter devices using test VID/PID values (e.g., `0xFFF1` / `0x8000`)
require a matching Matter integration in the Google Home Developer Console under
the same Google account as the Google Home app.
- Initial Matter commissioning cannot cross a Layer-3 VPN (such as WireGuard):
discovery relies on link-local mDNS multicast (`224.0.0.251:5353` /
`ff02::fb:5353`) sent directly out the phone's Wi-Fi interface, so the phone
must be on the same LAN as both the device and the target Google Home hub
(remote control and automations work normally once paired).
