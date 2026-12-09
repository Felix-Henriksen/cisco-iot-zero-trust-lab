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

**M3 (MQTT)**
- `zero-trust-iot-lab-m3-mqtt.pkt`: Endelig Packet Tracer-lab. Bygger på M4 (inkluderer ACL-ene) og legger til MQTT-broker (S1) og klienter (PC3 publiserer, PC1 abonnerer)
- `m3-*.png`: Simulation Mode, Event Log og `show access-lists` med treff på port 1883

**M4 (ACL)**
- `zero-trust-iot-lab-m4-acl.pkt`: Packet Tracer-lab etter ACL
- `r1-running-config-m4-acl.txt`: konfigurasjon (SW1 er uendret siden M2)
- `m4-ping-*.png`: tester etter ACL
- `m4-show-access-lists.png`: treff-tellere som viser at ACL-ene stopper trafikk

## Testmatrise: baseline før ACL (M2)

| Kilde | Mål | Tjeneste | Forventet | Faktisk | Kommentar |
|---|---|---|---|---|---|
| PC1 (VLAN 10) | Gateway 192.168.100.190 | ICMP | OK (ingen ACL) | OK | Baseline |
| PC1 (VLAN 10) | PC3 (VLAN 20) | ICMP | OK (ingen ACL) | OK | Baseline, TTL=127 via R1 |
| PC1 (VLAN 10) | S1 (VLAN 30) | ICMP | OK (ingen ACL) | OK | Baseline, TTL=127 via R1 |

## ACL-design

To extended ACL-er på R1, begge inbound på sitt eget sub-interface (nær kilden):
- `IoT_IN` på `g0/1.20`: IoT får kun sende TCP 1883 (MQTT) til brokeren S1. Alt annet nektes.
- `KONTOR_IN` på `g0/1.10`: ansatte får kun nå S1 på TCP 1883. Alt annet nektes.

**Designvalg:** ping (ICMP) til S1 er ikke tillatt, verken fra IoT eller kontor (Zero Trust: minst mulig tilgang).

**Kostnad i funksjonalitet:**
- Feilsøking: ping fungerer ikke mot S1 eller gatewayen. Gatewayen svarer «Destination host unreachable», så ACL-blokkering kan skilles fra tidsavbrudd, men man kan ikke sjekke om brokeren er oppe.
- Data hentes kun via brokeren. Faller brokeren ut, mister ansatte tilgang.
- Ny eller utskiftet IoT-enhet må få IP i VLAN 20-subnettet for å slippe gjennom ACL-en.

**Begrensninger:** trafikk innenfor samme VLAN går via switchen og filtreres ikke av ACL-ene. ACL-er er stateless, så svar på trafikk som starter i DMZ stoppes av ACL-ene på VLAN 10 og 20. MQTT på 1883 er i klartekst, og i produksjon bør MQTTS (8883) brukes i tillegg.

**MQTT-observasjoner:**
- Brukernavn og passord sendes i klartekst i CONNECT-meldingen (synlig i klientens Event Log). Segmentering styrer hvem som når brokeren, men beskytter ikke innholdet. Derfor trengs TLS (MQTTS, 8883) i tillegg.
- I Simulation Mode viser PDU-en TCP dst-port 1883 og TTL 127 (via R1), men ikke selve MQTT-innholdet.
- Etter at MAC-tabellen er nullstilt flommer switchen ukjent unicast ut i VLAN-et (PC5 og PC2 mottar og forkaster pakken). Dette skjer på lag 2 i SW1, så ACL-ene på R1 ser det ikke. Port Security er det aktuelle tiltaket på lag 2 (forklart som teori, ikke implementert i labben).
- Brokerens brukerliste i Packet Tracer overlever ikke alltid at filen åpnes på nytt, så `admin` / `admin` må legges inn på nytt.

## Testmatrise: etter ACL og MQTT (M3/M4)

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
| PC3 (IoT) | S1 (DMZ) | TCP 1883 (MQTT) | Tillat | Tillatt | Tilkobling og publish fungerer gjennom IoT_IN. Brukernavn og passord sendes i klartekst |
| PC1 (kontor) | S1 (DMZ) | TCP 1883 (MQTT) | Tillat | Tillatt | Abonnerer på hus/temp og mottar meldingen fra PC3 via brokeren |
