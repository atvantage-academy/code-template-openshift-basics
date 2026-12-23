# Musterlösungen · OpenShift-Grundlagen

Dieses Repository hält die **Musterlösungen** zu den Übungen der Schulung
„OpenShift – Grundlagen für Entwickler“ der ATVANTAGE Academy. Die Übungen selbst stehen in der
[Lernenden-Unterlage](https://atvantage-academy.github.io/training-material-container-technologies/openshift-grundlagen/).

**Sieh hier erst nach, wenn Du es selbst versucht hast.** Der Wert einer Übung
liegt im Suchen, nicht im Ergebnis – und im Kurs wird nach dem Weg gefragt, nicht
nach der Lösung.

## Die Lösungen stehen in den Pull Requests

Zu jeder Übung gehört ein Branch `loesung/«übung»` und ein Pull Request. Er baut auf
dem der vorherigen Übung auf, und sein Diff zeigt genau das, was **diese eine** Übung
hinzufügt.

➜ [Alle Lösungen ansehen](https://github.com/atvantage-academy/code-template-openshift-basics/pulls)

Dieselben Lösungen gibt es als Seiten – je Pull Request eine Version mit Dateibaum und
Diff. Sie sind auch dort erreichbar, wo github.com gesperrt ist:

➜ [Musterlösungen als Seiten](https://atvantage-academy.github.io/code-template-openshift-basics/)

Gebaut werden sie aus den offenen Pull Requests mit dem Werkzeug aus [academy-toolbox](https://github.com/atvantage-academy/academy-toolbox)
(Aufruf in `.github/workflows/pages.yml`) – bei jedem Push auf `main`, bei jeder Änderung an
einem Pull Request und von Hand mit `gh workflow run pages.yml`. Die Seite einer Lösung liegt
unter ihrem Branch, etwa `…/code-template-openshift-basics/loesung/backend-deployment/`; Reihenfolge und Titel der
Lösungen stehen in [`.github/pages/config.yml`](.github/pages/config.yml). Die lokale
Vorschau beschreibt die [README der Toolbox](https://github.com/atvantage-academy/academy-toolbox#lokale-vorschau).

Der Verweis auf den passenden Pull Request steht außerdem in jeder
Übungsbeschreibung.

## Die Manifeste wachsen mit

Die Rezeptverwaltung besteht aus drei Komponenten, und jede hat ihren Ordner:
`backend/`, `frontend/` und `postgres/`, ab dem Modul Helm zusätzlich
`helm-charts/`. Die Dateien darin werden von Übung zu Übung **fortgeschrieben** – das
Deployment des Backends aus der ersten Übung ist dasselbe, das in der Übung zu den
Health Checks seine Probes bekommt. Der Branch einer Übung enthält deshalb den
vollständigen Stand danach; anwenden lässt er sich je Komponente:

```bash
oc apply -f backend
```

## Routen und Hostnamen

Von außen erreichbar sind Backend und Frontend über **Routen** mit TLS
(`termination: edge`). Den Hostnamen vergibt OpenShift selbst; lies ihn nach dem Anlegen ab:

```bash
oc get route recipes-backend
```

Die Adresse des Backends im Frontend steht deshalb als Platzhalter `https://<backend-host>`
da – setz dort den Hostnamen der Route ein.

## Kubernetes

Die Lösungen des Schwesterkurses für Kubernetes liegen in
[`code-template-kubernetes-basics`](https://github.com/atvantage-academy/code-template-kubernetes-basics) – gleiche Übungen,
gleiche Ordner, anderer Zugang von außen. Ändert sich eine Übung beider Kurse, werden
beide Repos nachgezogen.

## Was hier nicht liegt

Zugangsdaten, Registry-Konten, kundenspezifische Adressen. Das Passwort der Datenbank
(`recipes-secret-pw`) ist Kursmaterial und ausdrücklich keine Empfehlung.

Die Übung „Erste Schritte mit oc“ hat keine Musterlösung – in ihr entsteht keine
Datei. Die Übung „Eine PostgreSQL-Datenbank bereitstellen“ hat ihre Lösung zusätzlich
aufdeckbar in der Übung selbst.
