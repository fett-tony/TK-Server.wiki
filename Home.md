# TK-Server Wiki

Willkommen in der technischen Dokumentation des TK-Servers. Hier findest du die Aufgaben der einzelnen Manager, ihre Satelliten und deren Zusammenspiel.

> **Entwicklungsstand:** Der TK-Server befindet sich noch im Aufbau und ist nicht zu 100 % einsatzbereit. Die Dokumente unterscheiden zwischen vorhandenem Quellcode und der in den UML-Unterlagen vorgesehenen Struktur.

## Manager und Satelliten

| Dokumentation | Inhalt |
|---|---|
| [RegistrationManager](TKBase_RegistrationManager_DOKU_AKTUELL) | Interne SIP-Registrierung, beteiligte Registrierungsbausteine und Abgleich mit der UML. |
| [RoutingManager](TKBase_RoutingManager_DOKU_AKTUELL) | Zielklassifikation und Zusammenarbeit mit den Bereichsroutern. |
| [SessionManager](TKBase_SessionManager_DOKU_AKTUELL) | Sessions, Call-ID-Zuordnungen und getrennte Legs A, B und D. |
| [CallManager](TKBase_CallManager_DOKU_AKTUELL) | Gesprächsabläufe, Bereichscontroller und Forking-Satelliten. |
| [RuntimeCallManager](TKBase_RuntimeCallManager_DOKU_AKTUELL) | Live-Gesprächszustände, Datenbankanzeige und Gesprächshistorie. |
| [MediaManager](TKBase_MediaManager_DOKU_AKTUELL) | RTP-Relay und Zusammenarbeit mit den bereichseigenen Medienpfaden. |
| [DTMF-Manager](TKBase_DTMF_Manager_DOKU_AKTUELL) | Tasteneingaben, getrennte Eingabepuffer und Übergabe an die Servicefunktionen. |
| [LogManager](TKBase_LogManager_DOKU_AKTUELL) | Gemeinsame Protokollierung, Ausgabeziele und Logkonfiguration. |

## Empfohlener Einstieg

1. Beginne beim [CallManager](TKBase_CallManager_DOKU_AKTUELL), um den Gesprächsablauf und die Bereichscontroller kennenzulernen.
2. Lies danach [RoutingManager](TKBase_RoutingManager_DOKU_AKTUELL) und [SessionManager](TKBase_SessionManager_DOKU_AKTUELL) für Zielentscheidungen und Gesprächskontexte.
3. Für Anmeldung und Live-Anzeige folgen [RegistrationManager](TKBase_RegistrationManager_DOKU_AKTUELL) und [RuntimeCallManager](TKBase_RuntimeCallManager_DOKU_AKTUELL).
4. Technische Querschnittsfunktionen beschreiben [MediaManager](TKBase_MediaManager_DOKU_AKTUELL), [DTMF-Manager](TKBase_DTMF_Manager_DOKU_AKTUELL) und [LogManager](TKBase_LogManager_DOKU_AKTUELL).


## Projekt

- [TK-Server – Quellcode und README](https://github.com/fett-tony/TK-Server)
- [Dokumentationsordner im Repository](https://github.com/fett-tony/TK-Server/tree/main/Wichtig/DOKU)
- [UML-Unterlagen](https://github.com/fett-tony/TK-Server/tree/main/Wichtig/UML)
- [SQL-Schema und Installationsdateien](https://github.com/fett-tony/TK-Server/tree/main/Wichtig/SQL%2BLDAP%28ADS%29)

Die Managerseiten enthalten ihre jeweiligen Schnittstellen, Satellitenbeziehungen, Ablaufbeschreibungen und Hinweise auf offene Soll-Ist-Unterschiede.
