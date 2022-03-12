# Unit Conversion API

## Einleitung
Der alleinige Auftraggeber (Stakeholder) ist ein kleines Labor in Wien. Der Kunde wünscht eine digitale Schnittstelle (API) zur Umrechnung von Maßeinheiten.

## Zweck
Die fertige Schnittstelle soll vom Kunden genutzt werden, um den internen Forschungsprozesses zu verbessern.

## Funktionale Anforderungen
Für Tests zur Verbesserung soll ein Prototyp der Schnittstelle entwickelt werden, der
  - Kilogramm (kg) in Gramm (g)
  - Gramm (g) in Kilogramm (kg)
  - Celsius (C) in Fahrenheit (F) und
  - Fahrenheit (F) in Celsius (C)

umrechnet.

## Technische Anforderungen
Der Kunde wünscht eine (vorerst systemagnostische) REST-based API auf Basis von Java und Spring Boot. Im Weiteren soll eine Continuous Integration Pipeline erstellt werden, die im Sinne der Continuous Delivery Build-Artefakte zur Verfügung stellt.

## Qualitätsanforderungen
Zum schnellen und effizienten Testen der Anforderungen sollen Unit Tests entwickelt werden. Zusätzlich wird von den Entwicklern auf freiwilliger Basis eine Postman-Collection bereitgestellt.

## Randbedingungen
Zwecks Traceability soll der gesamte DevOps-Prozess ausführlich dokumentiert und dem Kunden als Knowledge Base zur Verfügung gestellt werden.

## Schnittstellendefinition
### Endpoint `/api/convert`

An diesen Endpoint werden via `HTTP POST`-Methode der umzurechnende Wert sowie die Maßeinheiten im JSON-Format gesendet.

#### Request-Beispiel
```json
{
  "fromValue": 1000.0, [required, float]
  "fromType": "g", [required, string]
  "toType": "kg" [required, string]
}
```

#### Response-Beispiel
```json
{
  "valid": true, [boolean]
  "result": 1.0, [float]
  "fromValue": 1000.0, [float]
  "fromType": "g", [string]
  "toType": "kg" [string]
}
```
