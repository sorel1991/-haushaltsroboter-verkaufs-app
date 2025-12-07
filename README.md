
# Haushaltsroboter – Android (Frontend uniquement)

**FR** — Ouvrez le dossier `HaushaltsroboterVerkaufsApp` dans Android Studio → Laissez Gradle synchr. → Lancez sur un émulateur/appareil. 
L’application détecte automatiquement la langue du téléphone (français, anglais, allemand) et propose un formulaire d’**enregistrement client**. Les données sont enregistrées **localement** (SharedPreferences) : nom, e-mail, téléphone, adresse, langue préférée et consentement. 

**EN** — Open the `HaushaltsroboterVerkaufsApp` folder in Android Studio → Let Gradle sync → Run on a device/emulator. 
The app auto-selects the device language (English/French/German) and provides a **customer registration** form. Data are stored **locally** via SharedPreferences.

**DE** — Öffnen Sie den Ordner `HaushaltsroboterVerkaufsApp` in Android Studio → Gradle synchronisieren → Auf Gerät/Emulator starten. 
Die App verwendet automatisch die Gerätesprache (Deutsch/Englisch/Französisch) und bietet ein **Kunden-Registrierungsformular**. Daten werden **lokal** (SharedPreferences) gespeichert.

## Personnalisation / Customization / Anpassung
- Couleurs (vert/bleu/blanc) dans `app/src/main/res/values/colors.xml`
- Textes traduits dans `values/strings.xml`, `values-fr/strings.xml`, `values-de/strings.xml`
- Liste des langues (libellés) dans `values/arrays*.xml`

## Remarque / Note / Hinweis
- Ce projet est un **frontend** pur (pas de backend). Pour envoyer les données à un serveur, ajoutez une API (Retrofit/Volley) et un endpoint HTTPS.
