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

## Testmatrise
| Kilde | Mål | Tjeneste | Forventet | Faktisk | Kommentar |
|-------|-----|----------|-----------|---------|-----------|
