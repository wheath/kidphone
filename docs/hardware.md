# Hardware candidates

## Primary: SIMCom A7670E (LTE Cat-1, 2G fallback, GNSS)

- Bands per Waveshare's A7670E HAT: LTE B1, B3, B5, B7, B8, B20; 2G GSM 900/1800.
- GNSS built in on the E variant.
- Boards:
  - LilyGO T-A7670E R2 (ESP32 on board, about $33): https://lilygo.cc/products/t-sim-a7670e . Choose the E with GPS, not the G.
  - Waveshare A7670E Cat-1/GNSS HAT (no ESP32, about $29): https://www.waveshare.com/product/a7670e-cat-1-gnss-hat.htm
  - Waveshare ESP32-S3-A7670E-4G-EN dev board (about $42).

## Alternative: SIMCom SIM7670G (newer)

- LilyGO T-SIM7670G-S3 (ESP32-S3): https://lilygo.cc/en-bg/products/t-sim-7670g-s3 , docs https://wiki.lilygo.cc/products/t-sim-series/t-sim7670g-s3/
- Waveshare SIM7670G Cat-1/GNSS HAT (about $44): https://www.waveshare.com/wiki/SIM7670G_LTE_Cat-1/GNSS_HAT
- 2G fallback NOT confirmed. Ask the seller or SIMCom.

## Variant warnings

- A7670G: GPS on LilyGO's T-A7670G comes from a separate chip, not the module.
- LNXY-UBL variant of A7670E: no voice or SMS (per LilyGO wiki).
- SIM7670G-LNGV breakout listings on IndiaMART: "Data, SMS, No Call". No voice.
- A7670C variants are China-oriented bands. Avoid.
- LASE variants of the A7670/A7672/A7676 series: no GPS/GNSS (per a manual summary). FASE variants include GNSS.
- Check the full part number before buying, not just "A7670E".

## Practical cautions

- Power: SIMCom modules draw large current bursts. Use a proper battery or supply, not just a weak USB port.
- Antennas: use the supplied LTE and active GPS antennas.
- Insert the SIM before powering on (LilyGO boards).

## Not recommended

- SIM800L/SIM808: 2G only, dead end with shutdowns.
- SIM7600G-H: adds 3G (being shut down), costs 3 to 4 times more.

## Sources

- Nepal retail checked: Circuits Nepal sells SIM800L-class modules only (no A7670E/SIM7670G found).
- India: IndiaMART sellers list SIM7670G breakout boards. Sri Lanka: tronic.lk listed an A7670E module (out of stock).
