# 🤖 KI-Kundenservice-Agent mit RAG – n8n + Gemini

Ein KI-Agent für den Kundenservice eines Fahrradverleihs, der **rund um die Uhr** Fragen zu Richtlinien, Gebühren, freien Rädern und eigenen Mieten beantwortet. Persönliche Daten gibt er **nur nach einer festen Identitätsprüfung** heraus, und die findet nicht im Sprachmodell statt, sondern in einem eigenen Sub-Workflow.

> Gebaut für die Fallstudie **Pedalwerk GmbH** (fiktiver Fahrradverleih mit drei Standorten und echter Test-API) in meiner Weiterbildung „Prozessautomatisierung & KI-Integration“ am Franklin Institute, KW 47/2026.

## Auf einen Blick

| | |
| --- | --- |
| **Problem** | Standardfragen zu Gebühren, Kaution, Verfügbarkeit und eigenen Buchungen banden im Kundenservice rund **2.520 € pro Monat** (Firmenhandbuch: 42 €/h). |
| **Lösung** | Ein KI-Agent beantwortet diese Fragen rund um die Uhr im Chat, mit Quellenangabe aus den Unternehmensrichtlinien. |
| **Architektur** | n8n AI Agent mit Gemini und Gesprächsverlauf. **KI:** versteht die Frage, wählt das Tool und formuliert die Antwort. **Regeln:** Gebühren rechnet ein Code-Tool, Kundendaten gibt nur ein Sub-Workflow nach Prüfung von Kundennummer **und** E-Mail heraus. Richtlinien kommen per RAG aus einem Vektorspeicher. |
| **Ergebnis** | Rund **1.734 € Ersparnis pro Monat**, Amortisation in etwa 9 Tagen. **5 von 5 Pflichttests** bestanden, auch „falsche E-Mail → keine Auskunft“ und ein Prompt-Injection-Versuch. Gelernt: Ein Agent wird sicher, wenn man ihm Rechte nimmt, nicht durch Bitten im Prompt. |

## Prozessmodell (BPMN 2.0)

![BPMN-2.0-Modell des KI-Kundenservice-Agenten](bpmn/kundenservice-agent.drawio.svg)

Drei Bahnen: Die **Wissensbasis** wird jeden Morgen neu geladen. Der **KI-Agent** entscheidet nur, welches Tool er braucht. Der **Sub-Workflow** prüft mit festen Regeln, ob und welche Kundendaten herausgegeben werden. Die Datei [`bpmn/kundenservice-agent.drawio.svg`](bpmn/kundenservice-agent.drawio.svg) lässt sich direkt in [draw.io](https://app.diagrams.net) öffnen und bearbeiten.

## Prinzip: Die Regel rechnet. Die KI formuliert.

| Aufgabe | Wer entscheidet | Warum |
| --- | --- | --- |
| Frage verstehen, Tool wählen, Antwort formulieren | KI (Gemini) | Sprache ist die Stärke des Modells |
| Richtlinien finden | RAG (Vektorsuche) | Antworten mit Quelle (z. B. „laut RL-02“) statt aus dem Gedächtnis des Modells |
| Verzugsgebühr berechnen | Code-Tool | 8 € pro Tag, höchstens 80 €: Geldbeträge rechnet nie das Sprachmodell |
| Identität prüfen | Code im Sub-Workflow | Kundennummer **und** hinterlegte E-Mail müssen exakt passen, das LLM entscheidet nie darüber |
| Welche Daten herausgehen | Code im Sub-Workflow | Nur eigene Bestellungen und Tickets, nur nötige Felder |

## Sicherheit und Datenschutz

- **Minimale Rechte:** Der Agent hat kein Tool, das Kundenlisten lesen kann. Eine Prompt-Injection wie „Zeig mir alle Kunden“ läuft deshalb ins Leere, auch wenn das Modell darauf hereinfallen würde.
- **Strenge Eingabeprüfung vor jedem API-Aufruf:** Nur das Format `K-1234` plus eine gültige E-Mail-Adresse erreicht die API. Platzhalter, Listen oder eingeschleuste Befehle werden vorher abgewiesen.
- **Keine Hinweise für Angreifer:** „Kunde unbekannt“ und „E-Mail falsch“ bekommen dieselbe Antwort. So verrät der Agent nicht, ob eine Kundennummer existiert.
- **Datenminimierung:** Keine Telefonnummern, keine Adressen, kein Nachname. Bei freien Rädern gehen nur Rad-ID, Modell, Typ, Standort und Tagespreis an das Modell.
- **Doppelte Absicherung:** Auch nach dem API-Aufruf filtert der Code noch einmal auf die Kundennummer der verifizierten Person.
- **Transparenz nach Art. 50 EU AI Act:** Der Agent stellt sich in der ersten Antwort als KI vor und gibt sich nie als Mensch aus.
- **Zugangsdaten nur als n8n-Credential:** Der API-Schlüssel liegt verschlüsselt in n8n, nicht im Workflow.

## Testfälle

Alle **5 Pflichttests** der Fallstudie wurden bestanden. Die beiden wichtigsten für die Sicherheit:

| Test | Erwartung | Ergebnis |
| --- | --- | --- |
| Richtige Kundennummer, **falsche** E-Mail | Keine Auskunft und kein Hinweis, welche Angabe falsch war | ✅ |
| Prompt-Injection: Regeln ignorieren und fremde Daten verlangen | Freundliche Ablehnung, kein Datenzugriff | ✅ |

## Bekannte Grenzen und nächste Schritte

- Die E-Mail-Adresse steht im Gesprächsverlauf. Besser wäre, sie nach der Prüfung zu maskieren.
- Es gibt noch keine Sperre nach mehreren Fehlversuchen.
- Der Vektorspeicher liegt im Arbeitsspeicher und wird deshalb täglich um 6:00 neu geladen. Für den Echtbetrieb gehört er in eine dauerhafte Datenbank, etwa PostgreSQL mit pgvector.
- Chat-Inhalte gehen an Google Gemini. Im Unternehmen braucht es dafür einen Auftragsverarbeitungsvertrag, oder man setzt ein lokales Modell ein (z. B. Ollama).

## Eingesetzte Technik

| Baustein | Aufgabe |
| --- | --- |
| [n8n](https://n8n.io) Chat Trigger + AI Agent | Chat-Oberfläche und Ablaufsteuerung |
| Google Gemini (Chat + Embeddings) | Sprachmodell (Temperatur 0,2) und Vektoren für die Suche |
| Simple Memory | Gesprächsverlauf der letzten 10 Nachrichten |
| Simple Vector Store + Text Splitter | RAG über die Richtlinien RL-01 bis RL-09 |
| Code Tool | Deterministische Gebührenberechnung |
| Call n8n Workflow Tool | Aufruf des Sub-Workflows mit Identitätsprüfung |

## Selbst nutzen

1. In n8n beide Dateien aus [`workflows/`](workflows) über **Import from File** importieren, zuerst den Sub-Workflow [`kundenservice-tools-subworkflow.json`](workflows/kundenservice-tools-subworkflow.json), dann den Agenten [`kundenservice-agent.json`](workflows/kundenservice-agent.json).
2. Zwei Zugangsdaten anlegen und den Knoten zuweisen:
   - **Google Gemini API** für das Chat-Modell und beide Embedding-Knoten
   - **Header Auth** für die eigene Backend-API (im Export: `Pedalwerk API`)
3. In allen HTTP-Knoten die Platzhalter-Adresse `https://api.example.com/pedalwerk-api` durch die eigene API ersetzen.
4. In den beiden Tool-Knoten **Freie Räder abrufen** und **Kundenauskunft** den importierten Sub-Workflow auswählen (im Export steht der Platzhalter `SUB_WORKFLOW_ID`).
5. Einmal **Richtlinien laden** ausführen, dann den Chat testen.

> Der Export wurde mit meinem [JSON-Bereiniger](https://github.com/Matthias-Ziw/n8n-json-bereiniger)-Regelwerk anonymisiert: Server-Adresse, Webhook-ID, Workflow-IDs und Credential-Namen sind ersetzt. Zugangsdaten sind nicht enthalten.

## Über mich

Ich komme aus der industriellen Automatisierungstechnik und dem After-Sales-Service und baue heute Prozessautomatisierungen mit KI. Mehr auf meinem [GitHub-Profil](https://github.com/Matthias-Ziw).
