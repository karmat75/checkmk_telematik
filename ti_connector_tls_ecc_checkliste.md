# TI Connector TLS/ECC Checkliste (KoCo + secunet)

Zweck: Systematische Prüfung und Dokumentation bei TLS-Fehlern wie `WRONG_CURVE` zwischen Primärsystem/Monitoring und TI-Konnektor.

## 1) Rahmenbedingungen

- [ ] Datum/Uhrzeit der Prüfung: ____________________
- [ ] Standort/Einrichtung: ____________________
- [ ] Verantwortliche Person: ____________________
- [ ] Konnektor-Hersteller: ( ) KoCo  ( ) secunet  ( ) sonstige: ____________________
- [ ] Konnektor-Modell/Typ: ____________________
- [ ] Konnektor-Firmware-Version: ____________________
- [ ] Primärsystem/Client-System: ____________________
- [ ] Betroffener Endpunkt (z. B. EventService): ____________________

## 2) Konnektor-Stand und Betriebsmodus

- [ ] Aktueller, vom Hersteller/gematik empfohlener Firmwarestand installiert
- [ ] Konnektor nach Update neu gestartet
- [ ] `Verbindung nur via TLS` aktiviert
- [ ] HTTP-Zugriff nur für temporäre Tests (falls nötig) und dokumentiert

Notizen:

---

## 3) ECC/TLS-Konfiguration am Konnektor

### secunet
- [ ] `ECC-Ciphersuites verwenden` aktiviert
- [ ] `ECC-Zertifikat zur Authentisierung gegenüber Clientsystemen nutzen` aktiviert

### KoCo
- [ ] In `Verwaltung -> Clientsysteme` ECC-Konfiguration aktiv
- [ ] Bei `Authentisierung Konnektor` ECC-basiertes Zertifikat ausgewählt
- [ ] Bei `Authentisierung Clientsystem` ECC-basiertes Zertifikat ausgewählt

Notizen:

---

## 4) Client-Zertifikat (mTLS)

- [ ] Kein problematisches auto-generiertes Mischzertifikat verwendet
- [ ] Manuell erzeugtes ECC-Zertifikat vorhanden
- [ ] Kurve: `prime256v1` (NIST P-256)
- [ ] Extended Key Usage enthält `clientAuth`
- [ ] Zertifikat ist dem konkreten Clientsystem im Konnektor zugeordnet
- [ ] Passendes Key-/Cert-Paar im Client hinterlegt

Beispiel (Dokumentation):

- Cert-Datei: ____________________
- Key-Datei: ____________________
- Fingerprint (SHA256): ____________________
- Gültig von/bis: ____________________

## 5) Server-Zertifikat und Chain

- [ ] Serverzertifikat ist ECC-basiert und konsistent zur TLS-Konfiguration
- [ ] Vollständige Zertifikatskette im Konnektor hinterlegt
- [ ] SAN/CN passt zur verwendeten Zieladresse (IP/FQDN)
- [ ] Keine ungeplante Mischung RSA/ECC in der genutzten Kette

Notizen:

---

## 6) Reproduzierbarer TLS-Test (außerhalb Anwendung)

Empfohlener Test:

```bash
openssl s_client -connect <KONNEKTOR_IP>:443 -servername <SNI_ODER_IP> \
  -cert <CLIENT_CERT.pem> -key <CLIENT_KEY.pem> -showcerts
```

- [ ] Test als Root/Systemuser ausgeführt
- [ ] Test im produktiven Laufzeitkontext ausgeführt (z. B. `su - CTK -c '...'`)
- [ ] Kein `wrong curve` im Handshake
- [ ] Aushandlung erfolgreich (Cipher != `0000`)

Ergebnis:

- [ ] OK
- [ ] Fehler
- Fehlertext/Auszug: ____________________

## 7) Anwendungstest (SOAP/API)

- [ ] Endpoint aus `connector.sds` geprüft
- [ ] Request mit TLS/mTLS erneut getestet
- [ ] Kein TLS-Handshakefehler mehr
- [ ] Fachlicher SOAP-Response plausibel

Ergebnis:

- [ ] OK
- [ ] Fehler
- HTTP-/SOAP-Code: ____________________
- Meldung/Auszug: ____________________

## 8) Eskalation an Hersteller (falls weiterhin Fehler)

Wenn weiterhin `WRONG_CURVE` oder TLS-Abbruch auftritt:

- [ ] Ticket bei Hersteller eröffnet (KoCo/secunet)
- [ ] Mitgegeben:
  - [ ] Konnektor-Modell + Firmwarestand
  - [ ] TLS-/ECC-Einstellungen (Screenshots)
  - [ ] Zertifikatsprofil (Kurve, EKU, SAN)
  - [ ] `openssl s_client`-Ausgabe (vollständig)
  - [ ] Zeitpunkt/Quelle des Fehlers (Anwendung + Logauszug)

Ticket-ID: ____________________

## 9) Abschluss

- [ ] Ursache identifiziert
- [ ] Korrektur umgesetzt
- [ ] Monitoring/Agent wieder stabil
- [ ] Dokumentation abgelegt

Abgenommen von: ____________________
Datum: ____________________
