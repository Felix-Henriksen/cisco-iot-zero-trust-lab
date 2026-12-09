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

- `zero-trust-iot-lab-m2.pkt`: Packet Tracer-lab etter M2
- `sw1-running-config-m2.txt`, `r1-running-config-m2.txt`: konfigurasjon
- `sw1-vlan-brief-m2.txt`: VLAN-oversikt
- `m2-ping-*.png`: baseline-tester før ACL

## Testmatrise

| Kilde | Mål | Tjeneste | Forventet | Faktisk | Kommentar |
|---|---|---|---|---|---|
| PC1 (VLAN 10) | Gateway 192.168.100.190 | ICMP | OK (ingen ACL) | OK | Baseline |
| PC1 (VLAN 10) | PC3 (VLAN 20) | ICMP | OK (ingen ACL) | OK | Baseline, TTL=127 via R1 |
| PC1 (VLAN 10) | S1 (VLAN 30) | ICMP | OK (ingen ACL) | OK | Baseline, TTL=127 via R1 |
