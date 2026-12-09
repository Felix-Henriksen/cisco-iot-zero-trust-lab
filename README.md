# Cisco IoT Zero Trust Lab

Segmentering av IoT med VLAN og extended ACL-er i Packet Tracer.

**Forskningsspørsmål:** Hva koster segmenteringen i funksjonalitet?

## IP-plan

Tildelt nettverk: `192.168.100.0/24`, delt opp med VLSM.

| VLAN | Sone | Nettverk/prefiks | Subnettmaske | Gateway | Brukbare adresser | Antall hosts | Broadcast |
|------|------|------------------|--------------|---------|-------------------|--------------|-----------|
| 10 | IT/kontor | 192.168.100.128/26 | 255.255.255.192 | 192.168.100.190 | .129 - .190 | 62 | 192.168.100.191 |
| 20 | IoT | 192.168.100.0/25 | 255.255.255.128 | 192.168.100.126 | .1 - .126 | 126 | 192.168.100.127 |
| 30 | DMZ | 192.168.100.192/28 | 255.255.255.240 | 192.168.100.206 | .193 - .206 | 14 | 192.168.100.207 |

Gateway er den siste brukbare adressen i hvert subnett (ruterens sub-interface).

## Filer

**M2 (VLAN, trunk, ROAS)**
- `zero-trust-iot-lab-m2.pkt`: Packet Tracer-lab etter M2
- `sw1-running-config-m2.txt`, `r1-running-config-m2.txt`: konfigurasjon
- `sw1-vlan-brief.txt`: VLAN-oversikt
- `pingPC3.png`, `pingS1.png`, `pingGateway10.png`: baseline-tester før ACL

**M4 (ACL)**
- `zero-trust-iot-lab-m4-acl.pkt`: Packet Tracer-lab etter ACL
- `r1-running-config-m4-acl.txt`: konfigurasjon (SW1 er uendret siden M2)
- `m4-ping-*.png`: tester etter ACL
- `m4-show-access-lists.png`: treff-tellere som viser at ACL-ene stopper trafikk

## Testmatrise

| Kilde | Mål | Tjeneste | Forventet | Faktisk | Kommentar |
|---|---|---|---|---|---|
| PC1 (VLAN 10) | Gateway 192.168.100.190 | ICMP | OK (ingen ACL) | OK | Baseline |
| PC1 (VLAN 10) | PC3 (VLAN 20) | ICMP | OK (ingen ACL) | OK | Baseline, TTL=127 via R1 |
| PC1 (VLAN 10) | S1 (VLAN 30) | ICMP | OK (ingen ACL) | OK | Baseline, TTL=127 via R1 |

## Testmatrise: etter ACL (M4)

| Kilde | Mål | Tjeneste | Forventet | Faktisk | Kommentar |
|---|---|---|---|---|---|
| PC3 (IoT) | PC1 (kontor) | ICMP | Blokkert | Blokkert | Gateway svarer «Destination host unreachable» |
| PC3 (IoT) | S1 (DMZ) | ICMP | Blokkert | Blokkert | Kun TCP 1883 er tillatt |
| PC1 (kontor) | PC3 (IoT) | ICMP | Blokkert | Blokkert | Ansatte når ikke IoT direkte |
| PC1 (kontor) | S1 (DMZ) | ICMP | Blokkert | Blokkert | Ping stengt. Kostnad: feilsøking |
| PC1 (kontor) | Gateway 192.168.100.190 | ICMP | Blokkert | Blokkert | Ping til egen gateway er stengt |
| PC3 (IoT) | Gateway 192.168.100.126 | ICMP | Blokkert | Blokkert | Samme, enheter kan ikke teste egen gateway |
| PC5 (DMZ) | PC1 (kontor) | ICMP | Blokkert (svaret stoppes) | Blokkert (tidsavbrudd) | Stateless ACL: forespørselen kommer fram, svaret stoppes av KONTOR_IN. Gir tidsavbrudd, ikke «unreachable» |
| PC3 (IoT) | PC4 (IoT) | ICMP | OK | OK | TTL=128 (ikke 127): trafikken går via switchen og ikke via ruteren, så ACL-ene ser den ikke |
| PC3 (IoT) | S1 (DMZ) | TCP 1883 (MQTT) | Tillat | Ikke testet | Krever kjørende MQTT-broker på S1 |
| PC1 (kontor) | S1 (DMZ) | TCP 1883 (MQTT) | Tillat | Ikke testet | Krever kjørende MQTT-broker på S1 |
