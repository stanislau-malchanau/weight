---
title: Datenschutzerklärung von BMI Rechner
lang: de
---

# Datenschutzerklärung von BMI Calculator: Weight Journal

*Dies ist eine Übersetzung. Weicht sie von der [englischen Fassung](../privacy) ab, ist die englische Fassung maßgeblich.*

Gültig ab: 2026-12-06

Diese Erklärung beschreibt, wie BMI Calculator: Weight Journal (auf dem Home-Bildschirm „BMI Rechner“, die „App“), entwickelt von Stanislau Malchanau („wir“, „uns“), mit Ihren Informationen umgeht. Kurz gesagt: **Wir erheben, verkaufen oder teilen Ihre personenbezogenen Daten nicht. Ihr Gewicht und Ihre Körpermaße bleiben auf Ihrem iPhone und in Apple Health, wenn Sie es verbinden. Keine Zahl über Ihren Körper wird jemals an uns, an unsere Analyse oder an sonst jemanden gesendet. Die App ist kein Medizinprodukt und gibt keine medizinische Beratung.**

## 1. Von der App gespeicherte Daten

Die App speichert Folgendes auf Ihrem Gerät: Ihre Messungen (das Gewicht, die Einheit, in der Sie es eingegeben haben, Datum, Uhrzeit und Zeitzone, eine optionale Notiz und die Herkunft der Messung, zum Beispiel in der App eingetippt, aus Apple Health oder aus einer von Ihnen importierten Datei), Ihre Größe und Ihre Taillenmaße, Ihr Geburtsjahr und Ihren Geburtsmonat (oder das vollständige Datum, wenn Apple Health es kennt), Ihr Geschlecht, falls die App danach fragen musste (nur bei Personen unter 20 Jahren, siehe Abschnitt 9), Ihr Ziel (abnehmen, zunehmen, Gewicht halten oder nur aufzeichnen, mit Zielgewicht, Tempo und Daten), Pausen, die Sie einlegen (mit ihrem Grund, etwa Krankheit, Urlaub oder Schwangerschaft), wie oft und wann Sie sich wiegen möchten, Ihre Antworten auf die Fragen beim ersten Start und Ihre Einstellungen (Einheiten, die BMI-Grenzwerte, „Ohne Zahlen“, Töne und Vibration). Gelöschte Messungen bleiben 30 Tage lang unter „Zuletzt gelöscht“, damit Sie sie zurückholen können.

Diese Aufzeichnungen beschreiben Ihren Körper, und viele Gesetze behandeln solche Informationen als Gesundheitsdaten. Sie verlassen nie Ihr Gerät und die Orte, die Sie selbst wählen (Apple Health, Abschnitt 2; eine Datei, die Sie exportieren, Abschnitt 8). Wir betreiben keine Server, die Ihre Aufzeichnungen empfangen, wir haben keinen Zugriff darauf, und die App sendet sie nie an einen Online-KI-Dienst oder an sonst jemanden.

## 2. Apple Health

Apple Health ist optional; das Tagebuch funktioniert auch ohne. Wenn Sie es erlauben,

- schreibt die App jede Messung, die Sie in der App hinzufügen, Ihre Größe, Ihren Taillenumfang und Ihren Body-Mass-Index in Apple Health, damit andere Apps und die Apps Ihrer Arztpraxis sie nutzen können;
- liest die App aus Apple Health Ihr Gewicht (zum Beispiel von einer smarten Waage oder aus einer anderen App), Ihre Größe, Ihren Taillenumfang, Ihren Körperfettanteil, Ihre fettfreie Körpermasse, Ihr Geburtsdatum und Ihr biologisches Geschlecht, damit Messungen Ihrer Waage in Ihren Trend einfließen und Ihr BMI passend zu Ihrem Alter berechnet wird. Die App kann im Hintergrund geweckt werden, wenn ein neues Gewicht in Apple Health eintrifft.

Was die App aus Apple Health liest, bleibt auf Ihrem iPhone. Gesundheitsdaten werden nie für Werbung oder Marketing verwendet, nie verkauft, nie an unsere Nutzungsanalyse gesendet (Abschnitt 6), von der App nie in iCloud gespeichert (Abschnitt 3) und nie mit jemandem geteilt. Apple Health speichert und synchronisiert seine eigenen Daten gemäß der Datenschutzrichtlinie von Apple (https://www.apple.com/legal/privacy/). Was die App lesen und schreiben darf, können Sie jederzeit in iOS unter Einstellungen > Datenschutz & Sicherheit > Health > BMI Rechner oder in der Health-App ändern.

## 3. iCloud

Wenn Sie bei iCloud angemeldet sind, synchronisiert die App nur ihre Einstellungen, die keine Zahl über Ihren Körper enthalten (etwa Einheiten, Uhrzeiten der Erinnerungen, den Rhythmus der Messungen und „Ohne Zahlen“), über CloudKit von Apple in der privaten Datenbank Ihres eigenen iCloud-Accounts, damit sie auf einem neuen iPhone da sind. Ihre Messungen, Ihre Größe und andere Maße speichert die App nie in iCloud; auf einem neuen iPhone kommen sie aus Apple Health zurück, das sie selbst zwischen Ihren Geräten überträgt. Wir können Ihre iCloud-Daten weder sehen noch lesen. Wenn sich eine Einstellung ändert, kann der Push-Dienst von Apple die App wecken, damit sie die Änderung abruft; diese Mitteilung enthält keine Ihrer Daten. Auch das iCloud-Backup Ihres iPhone kann die Daten der App enthalten, gemäß den Bedingungen von Apple.

## 4. Mitteilungen, Widgets und die morgendliche Live-Aktivität

Erinnerungen an das Wiegen werden auf Ihrem iPhone geplant, und nur, wenn Sie Mitteilungen erlauben. Sie enthalten keine Zahlen. Widgets lesen die Daten der App auf Ihrem Gerät; auf dem Sperrbildschirm blenden sie Zahlen aus, bis das iPhone entsperrt ist, und im Modus „Ohne Zahlen“ zeigen sie keine.

Wenn Sie die morgendliche Live-Aktivität einschalten, erscheint sie zur gewählten Uhrzeit auf Ihrem Sperrbildschirm, auch wenn die App nicht läuft. Dafür sendet die App unserem kleinen Relay-Server den Push-Token von Apple zum Starten der Live-Aktivität, die von Ihnen gewählten Tage und die Uhrzeit sowie Ihre Zeitzone. Es werden kein Gewicht, keine andere Zahl über Ihren Körper, kein Name, keine E-Mail-Adresse, kein Account und keine Gerätekennung gesendet. Zu dieser Uhrzeit bittet der Server den Push-Dienst von Apple, die Live-Aktivität auf Ihrem iPhone zu starten. Der Server bewahrt den Token und den Zeitplan nur auf, solange die morgendliche Live-Aktivität eingeschaltet ist, und löscht beides, wenn Sie sie ausschalten. Der Server läuft auf Cloudflare Workers; wie jeder Internetdienst sieht Cloudflare die IP-Adresse einer Anfrage, während es sie zustellt, kann kurzlebige technische Protokolle zu Sicherheits- und Zuverlässigkeitszwecken gemäß seiner eigenen Datenschutzrichtlinie (https://www.cloudflare.com/privacypolicy/) aufbewahren, und wir speichern diese Adresse nicht. Wenn Sie Live-Aktivitäten für die App in den iOS-Einstellungen ausschalten, wird nichts gesendet.

## 5. Käufe

Abonnements werden von Apple über den App Store verkauft und abgewickelt. Wir erhalten Ihre Zahlungsdaten nicht. Apple teilt der App mit, ob Ihr Abonnement aktiv ist, welchen Plan Sie gewählt haben, mit seinem Preis, ob die Verlängerung eingeschaltet ist und ob für Ihren Apple Account ein Angebot verfügbar ist; Abschnitt 6 beschreibt, was davon an unsere Nutzungsanalyse geht.

## 6. Nutzungsanalyse und Absturzberichte

Um zu erfahren, welche Funktionen helfen und wo die App im Weg steht, sendet die App anonyme Nutzungssignale an TelemetryDeck, einen Analysedienst der TelemetryDeck GmbH (Augsburg, Deutschland) mit Servern in der EU. Der Code von TelemetryDeck ist der einzige Code in der App, der nicht von Apple oder von uns stammt. Ein Signal benennt eine Aktion in der App: zum Beispiel, dass ein Schritt des ersten Starts abgeschlossen und welche seiner Auswahlantworten gewählt wurde (was Ihnen bekannt vorkam, die Art des Ziels aus der Liste, wie oft pro Woche Sie sich wiegen möchten, ob Sie auf das Verbinden mit Apple Health getippt und ob Sie Erinnerungen erlaubt haben), wie lange die erste Messung gedauert hat, dass in der App eine Messung hinzugefügt wurde und in welcher Einheit, dass ein Ziel festgelegt wurde (nur seine Art), dass eine Ansicht geöffnet, ein PDF-Bericht erstellt (sein Zeitraum und seine Seitenzahl) oder eine Datei importiert wurde (mit einer ungefähren Zahl ihrer Zeilen), dass der Abo-Bildschirm oder ein Angebot angezeigt, ein Plan gewählt oder ein Abonnement abgeschlossen, verlängert, wiederhergestellt oder erstattet wurde, dass die App um eine Bewertung gebeten hat, oder, als kurzer Fehlercode, dass etwas nicht funktioniert hat, etwa dass der App Store nicht antwortete. Es enthält einen auf die Stunde gerundeten Zeitstempel und allgemeine technische Angaben: die Versionen der App und von iOS, das Gerätemodell, die Sprache, die Region und die Zeitzone sowie Anzeige- und Bedienungshilfen-Einstellungen wie den Dunkelmodus oder die Textgröße. Wenn ein Abonnement beginnt oder sich verlängert, enthält sein Signal außerdem den Plan, seinen in US-Dollar umgerechneten Preis, die Währung und das Land Ihres App Stores, damit wir sehen, welche Pläne gewählt werden.

Ein Signal enthält nie Ihr Gewicht, Ihre Größe, Ihre Taille, Ihren BMI, Ihr Körperfett, Ihr Zielgewicht oder eine andere Zahl über Ihren Körper, nicht Ihr Alter oder Ihr Geschlecht, nicht Ihre Notizen, nichts, was die App aus Apple Health liest (nicht einmal, dass von dort eine Messung kam), nicht Ihren Namen, Ihre E-Mail-Adresse, Ihren Apple Account oder Ihren Standort. Ihre Installation wird nur durch eine zufällige Kennung erkannt, die die App vor dem Senden mit einem Salt versieht und hasht, sodass die Signale nicht auf Sie zurückgeführt oder über Apps hinweg verfolgt werden können. TelemetryDeck speichert keine IP-Adressen und verwendet keine Cookies. Wir betrachten diese Signale nur als Statistik, um die App zu verbessern; wir verkaufen sie nicht, geben sie nicht an Werbetreibende weiter und nutzen sie nicht, um Sie zu verfolgen. Die App enthält keinen Werbe- oder Tracking-Code und verfolgt Sie nicht über andere Apps oder Websites hinweg.

Unabhängig davon kann Apple uns zusammengefasste, anonyme Nutzungsstatistiken und Absturzberichte zur Verfügung stellen, wenn Sie sich in iOS unter Einstellungen > Datenschutz & Sicherheit > Analyse & Verbesserungen dafür entscheiden, Analysedaten mit App-Entwicklern zu teilen. Diese lassen keinen Rückschluss auf Sie zu.

## 7. Game Center

Wenn Sie bei Game Center angemeldet sind, werden Erfolge für regelmäßiges Wiegen unter Ihrem Game Center-Account an Game Center von Apple gemeldet und gemäß der Datenschutzrichtlinie von Apple behandelt. Ein Erfolg sagt nur, dass eine Serie oder ein Meilenstein erreicht wurde; kein Gewicht und keine andere Zahl über Ihren Körper wird gesendet, und es gibt keine Bestenlisten. Ihre Game Center-Identität erhalten wir nicht.

## 8. Import und der PDF-Bericht

Der Import einer CSV-Datei aus einer anderen Gewichts-App und ein PDF-Bericht über einen Zeitraum für Ihre Arztpraxis entstehen auf Ihrem Gerät. Die App liest nur die Datei, die Sie auswählen, und ein Bericht geht nur dorthin, wohin Sie ihn über das Teilen-Menü senden; er enthält die Messungen, die Größe, das Alter, das Geschlecht und das Ziel dieses Zeitraums, teilen Sie ihn daher nur mit Personen, denen Sie vertrauen.

## 9. BMI und Gesundheitsinformationen

Die App zeigt Ihren Body-Mass-Index und einen gesunden Gewichtsbereich nur zur Orientierung. Sie verwendet die Bereiche der Weltgesundheitsorganisation für Erwachsene oder die Bereiche der Gesundheitsbehörden von Japan, Korea oder Taiwan, wenn die Region Ihres iPhone dort eingestellt ist (Sie können die Grenzwerte in den Einstellungen ändern); für Personen unter 20 Jahren die BMI-Perzentilen nach Alter der US-amerikanischen Centers for Disease Control and Prevention (CDC); und das Verhältnis von Taille zu Körpergröße. Für Personen unter 18 Jahren legt die App kein Zielgewicht fest. Die App ist kein Medizinprodukt, sie diagnostiziert, behandelt oder verhindert keine Erkrankung und gibt keine medizinische Beratung. Sprechen Sie mit einer Ärztin oder einem Arzt, bevor Sie Ihr Gewicht gezielt verändern, besonders wenn Sie schwanger oder unter 18 Jahre alt sind oder mit einer Essstörung oder einer anderen Erkrankung leben.

## 10. Was die App nicht tut

Die App liest weder Ihren Standort noch Ihre Kontakte, Ihre Fotomediathek, Ihre Kamera oder Ihr Mikrofon, und sie hat kein Konto, keine Anmeldung, keine Werbung, keinen Chat und keinen öffentlichen Feed.

## 11. Kinder

Die App richtet sich nicht an Kinder unter 13 Jahren und erhebt wissentlich keine personenbezogenen Informationen von irgendjemandem, auch nicht von Kindern unter 13 Jahren (oder dem entsprechenden Alter in Ihrem Land). Alles, was eine Person eingibt, bleibt auf ihrem Gerät und in ihrem eigenen Apple Health.

## 12. Aufbewahrung und Löschung von Daten

Die Daten bleiben, solange Sie sie behalten. Sie können eine Messung in der App jederzeit löschen; sie wartet 30 Tage unter „Zuletzt gelöscht“ und ist dann aus der App verschwunden. Eine Messung, die die App in Apple Health geschrieben hat, wird dort im selben Moment gelöscht (und erneut geschrieben, wenn Sie sie zurückholen); Sie können außerdem beliebige Health-Daten in der Health-App löschen. Alles, was die App aufbewahrt, löschen Sie, indem Sie die App löschen, und ihre Einstellungen in iCloud in iOS unter Einstellungen > [Ihr Name] > iCloud > Accountspeicher verwalten > BMI Rechner. Da wir keine Kopie haben, gibt es für uns nichts weiter zu löschen. Nutzungssignale sind anonym und können Ihnen nicht zugeordnet werden, und unser Relay-Server bewahrt nichts über Sie auf, sobald die morgendliche Live-Aktivität ausgeschaltet ist, daher gibt es von beidem keinen persönlichen Datensatz, den man nachschlagen oder löschen könnte.

## 13. Ihre Rechte

Je nachdem, wo Sie leben (zum Beispiel nach der DSGVO in der EU, der UK GDPR, dem CCPA/CPRA in Kalifornien, dem APPI in Japan, dem PIPA in Korea oder dem LGPD in Brasilien), haben Sie möglicherweise das Recht auf Auskunft, Berichtigung, Löschung und Übertragbarkeit Ihrer personenbezogenen Daten sowie das Recht, der Verarbeitung zu widersprechen oder sie einschränken zu lassen. Da wir Ihre Daten nicht besitzen, können Sie diese Rechte direkt auf Ihrem Gerät, in Apple Health und in iCloud wie oben beschrieben ausüben; der PDF-Bericht und der eigene Export von Apple Health geben Ihnen Ihre Messungen. Sie können sich mit jeder Anfrage oder Frage auch an uns wenden und sich bei Ihrer örtlichen Datenschutzbehörde beschweren.

Wir verkaufen oder teilen keine personenbezogenen Informationen im Sinne des CCPA/CPRA.

## 14. Änderungen

Wenn sich diese Erklärung ändert, aktualisieren wir das Datum oben und informieren Sie bei wesentlichen Änderungen in der App.

## 15. Kontakt

Stanislau Malchanau, Belarus
E-Mail: 7tam.official@gmail.com
