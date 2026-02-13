# ALanWaker Benutzerhandbuch

Willkommen bei ALanWaker! Eine minimalistische Wake-on-LAN-Anwendung mit Unterstützung für Kurzbefehle und Siri-Sprachsteuerung.

## 📱 Grundlegende Verwendung

### Gerät hinzufügen

1. Öffnen Sie die ALanWaker-App
2. Tippen Sie auf die Schaltfläche „+" unten rechts
3. Geräteinformationen ausfüllen:
   - **Gerätename**: Geben Sie Ihrem Gerät einen einprägsamen Namen (z.B. „Mein PC")
   - **MAC-Adresse**: Die MAC-Adresse des Netzwerkadapters (Format: AA:BB:CC:DD:EE:FF)
   - **IP-Adresse** (optional): Die lokale Netzwerk-IP-Adresse des Geräts
   - **Sendemodus**:
     - Broadcast-Modus (empfohlen): Sendet Wake-Paket an das gesamte lokale Netzwerk
     - Direktmodus: Sendet Wake-Paket direkt an die angegebene IP
4. Tippen Sie auf „Speichern"

### Gerät aufwecken

Tippen Sie auf dem Hauptbildschirm auf eine Gerätekarte, um das Wake-Signal zu senden.

## 🎯 Kurzbefehle verwenden

### iOS-Einrichtung

1. **Geräte in ALanWaker hinzufügen**
   - Stellen Sie sicher, dass Sie die Geräte hinzugefügt haben, die Sie aufwecken möchten

2. **App-Symbol lange drücken**
   - Drücken Sie lange auf das ALanWaker-Symbol auf Ihrem Startbildschirm
   - Bis zu 4 häufig verwendete Geräte werden als Schnellaktionen angezeigt
   - Tippen Sie, um das entsprechende Gerät schnell aufzuwecken

3. **Siri-Kurzbefehle erstellen**
   
   Methode 1: Über die Kurzbefehle-App
   - Öffnen Sie die integrierte „Kurzbefehle"-App
   - Tippen Sie oben rechts auf „+", um einen neuen Kurzbefehl zu erstellen
   - Tippen Sie auf „Aktion hinzufügen"
   - Suchen Sie nach „ALanWaker" oder „App öffnen"
   - Wählen Sie „App öffnen" → Wählen Sie ALanWaker
   - Tippen Sie auf den Kurzbefehls-Namen und benennen Sie ihn in „Meinen PC aufwecken" um
   - Tippen Sie auf „Fertig"

   Methode 2: Über Siri-Vorschläge
   - Öffnen Sie „Einstellungen" → „Siri & Suchen"
   - Finden Sie ALanWaker
   - Fügen Sie aus „Vorgeschlagene Kurzbefehle" hinzu

4. **Siri-Sprachsteuerung verwenden**
   - Sagen Sie: „Hey Siri, wecke meinen PC auf"
   - Oder: „Hey Siri, führe meinen PC aufwecken aus"

### Android-Einrichtung

1. **App-Symbol lange drücken**
   - Drücken Sie lange auf das ALanWaker-Symbol auf Ihrem Startbildschirm
   - Bis zu 4 häufig verwendete Geräte werden als Schnellaktionen angezeigt
   - Tippen Sie, um das entsprechende Gerät schnell aufzuwecken

2. **Startbildschirm-Verknüpfungen hinzufügen**
   - Drücken Sie lange auf das App-Symbol
   - Ziehen Sie die Schnellaktion auf Ihren Startbildschirm
   - Erstellen Sie Ein-Tipp-Wake-Symbole auf Ihrem Desktop

3. **Google Assistant verwenden**
   - Sagen Sie: „OK Google, öffne ALanWaker"
   - Tippen Sie dann auf das Gerät, das Sie aufwecken möchten

## 💡 Tipps und Tricks

### Stellen Sie sicher, dass das Gerät Wake-on-LAN unterstützt

Stellen Sie vor der Verwendung sicher, dass auf Ihrem Zielgerät die Wake-on-LAN-Funktion aktiviert ist:

**Windows-PC:**
1. Öffnen Sie den „Geräte-Manager"
2. Finden Sie Ihren Netzwerkadapter, klicken Sie mit der rechten Maustaste und wählen Sie „Eigenschaften"
3. Gehen Sie zur Registerkarte „Energieverwaltung"
4. Aktivieren Sie „Gerät kann den Computer aus dem Ruhezustand aktivieren"
5. Gehen Sie zur Registerkarte „Erweitert"
6. Finden Sie „Wake on Magic Packet" oder „Wake on LAN" und setzen Sie es auf „Aktiviert"

**BIOS-Einstellungen:**
1. Starten Sie Ihren Computer neu und rufen Sie das BIOS auf (normalerweise Entf oder F2)
2. Finden Sie Energieverwaltungsoptionen
3. Aktivieren Sie „Wake on LAN" oder „PME Event Wake Up"
4. Speichern und beenden

### MAC-Adresse abrufen

**Windows:**
```
Öffnen Sie die Eingabeaufforderung und geben Sie ein: ipconfig /all
Suchen Sie nach „Physische Adresse"
```

**macOS:**
```
Öffnen Sie das Terminal und geben Sie ein: ifconfig
Suchen Sie nach der „ether"-Adresse
```

**Linux:**
```
Öffnen Sie das Terminal und geben Sie ein: ip link show
oder: ifconfig
```

### Netzwerkanforderungen

- Geräte müssen sich im selben lokalen Netzwerk befinden
- Router muss Broadcast-Paket-Weiterleitung unterstützen
- Für den Direktmodus müssen Sie die IP-Adresse des Geräts kennen
- Einige Router erfordern möglicherweise eine Port-Weiterleitungskonfiguration (UDP-Port 9)

## ❓ Häufig gestellte Fragen

**F: Warum schlägt das Aufwecken fehl?**
- Überprüfen Sie, ob auf dem Gerät Wake-on-LAN aktiviert ist
- Überprüfen Sie, ob die MAC-Adresse korrekt eingegeben wurde
- Stellen Sie sicher, dass Gerät und Telefon im selben lokalen Netzwerk sind
- Versuchen Sie, den Sendemodus zu wechseln (Broadcast/Direkt)

**F: Kann ALanWaker in Kurzbefehlen nicht finden?**
- Stellen Sie sicher, dass Sie die App mindestens einmal geöffnet haben
- Versuchen Sie, Ihr Telefon neu zu starten
- Überprüfen Sie, ob Ihre iOS-Version Kurzbefehle unterstützt

**F: Siri erkennt den Kurzbefehl nicht?**
- Stellen Sie sicher, dass der Kurzbefehlsname klar und leicht verständlich ist
- Versuchen Sie, die Siri-Phrase neu aufzunehmen
- Überprüfen Sie die Siri-Spracheinstellungen

**F: Kann ich Geräte remote aufwecken?**
- Diese App unterstützt nur das Aufwecken im lokalen Netzwerk
- Remote-Wake erfordert Router-Port-Weiterleitung und dynamische DNS-Unterstützung

## 📞 Support und Feedback

Wenn Sie auf Probleme stoßen oder Vorschläge haben, reichen Sie bitte ein Issue auf GitHub ein.

---

Viel Spaß! 🚀
