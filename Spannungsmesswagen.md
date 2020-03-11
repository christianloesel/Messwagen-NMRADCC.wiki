[[https://raw.githubusercontent.com/ghostriderace/Messwagen-NMRADCC/master/Spannungsmesswagen/view.jpg]]
Die Decoder-/Messplatine des Spannungsmesswagen wird durch das Modellbahngleis mit Strom versorgt.

Ein ATmega328P ließt mithilfe eines 6N137 Optokopllers und der NMRADCC Bibliothek das Gleissignal aus.
Programmiert sind neben fahrtrichtungsabhängigem Spitzensignal ein Port für Innenbeleuchtung, sowie die Anzeige der Messwerte des angebundenen Spannungsteilers. Dieser kann mittels Relais vom Mittelscheifer auf den Stromabnehmer umgeschaltet werden.

== Funktionsmapping ==
{|
! F
! Zuordnung
|-
| F0
| Spitzensignal
|-
| F1
| Innenbeleuchtung
|-
| F2
| Spannungsmessung Radsatz - Mittelschleifer
|-
| F3
| Pantograf heben/senken
|-
| F2 & F3
| Spannungsmessung Radsatz - Oberleitung
|-
| F4
| Display dimmen
|}

== BOM ==
{|
! Referenz
! Wert
! Lieferant
! Artikelnummer
! Menge
|-
| C4,C1,C8,C6
| 100nF
| Reichelt
| KEM X7R0805 100N
| 4
|-
| C3,C2
| 22pF
| Reichelt
| KEM C0G0805 22P
| 2
|-
| C7
| 680µF
| Reichelt
| FK 680/25 SP
| 1
|-
| D2
| B 140 F
| Reichelt
| B 140 F
| 1
|-
| D1
| 1N4148
| Reichelt
| 1N 4148 SMD
| 1
|-
| IC3
| ATmega328
| Reichelt
| ATMEGA 328P-AU
| 1
|-
| IC1
| D_Bridge
| Reichelt
| SMD DB1A70
| 1
|-
| IC4
| 6N137
| Reichelt
| 6N 137 & GS 8
| 1
|-
| IC2
| TSR_1-2450
| Reichelt
| TSR 1-2450
| 1
|-
| IC5
| ULN2003
| Reichelt
| ULN 2003 AD SMD
| 1
|-
| IC6
| MPU6050
| Reichelt
| DEBO SENS 3AXISH
| 1
|-
| J2
| Display
| Reichelt
| SL 1X36W 2,54
| 1
|-
| J1
| ISP
| Reichelt
| MPE 087-2-006
| 1
|-
| Q1
| 16MHz
| Reichelt
| 16,0000-HC49-SMD
| 1
|-
| R11,R5,R9,R8,R4
| 10K
| Reichelt
| RND 0805 1 10K
| 5
|-
| R7
| 1K5
| Reichelt
| RND 0805 1 1,5K
| 1
|-
| R1,R2,R3
| je nach LED
| 
| 0805
| 3
|- 
| R10
| 100R
| Reichelt
| RND 0805 1 100
| 1
|}