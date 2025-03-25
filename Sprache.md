# Sprache
Die App unterstützt verschiedene Sprachen, welche abhängig der individuellen Handyeinstellung gewählt werden.

## Unterstützte Sprachen
- Englisch 'en'
- Deutsch 'de'

## How To (Technisch)
In die jeweilige Datei (lib/l10n/app_<language>.arb) den String nach folgendem Schema einfügen:

"&lt;Variablenname&gt;": "&lt;Übersetzung&gt;",
"@&lt;Variablenname&gt;": { "description": "&lt;Beschreibung&gt;" }

## Weiter Informationen
Wenn speziellere Sachen im Text angezeigt werden sollen wie Sonderzahlen Daten oder Zahlen gibt es noch spezielle Syntax für Beispielsweise automatisches umrechnen.

https://docs.flutter.dev/ui/accessibility-and-internationalization/internationalization
