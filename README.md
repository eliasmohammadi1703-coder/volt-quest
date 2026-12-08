# Volt Quest

Ein Lernspiel im Retro-Pixel-Stil, das die Grundlagen der Elektrotechnik von Null an beibringt – bis hin zu eigenen Bauprojekten.

**Spielen:** https://eliasmohammadi1703-coder.github.io/volt-quest/

## Spielprinzip

- Jeder Skill hat drei Phasen: **Theorie** (Mentor AMPI erklärt), **Experiment** (interaktive Schaltungssimulation mit Aufgabe) und **Quiz**.
- Der **Skill-Pfad** zeigt alle 27 Skills mit Voraussetzungen. Farbpunkte zeigen, welche Projekte einen Skill brauchen.
- Fünf **Endprojekte** mit Stückliste, Bauplan und Design-Check:
  - Wetterstation (Elektronik im 3D-Druck-Gehäuse)
  - Roboterarm (Mechanik, Servos, Getriebe)
  - RGB-Lampe (LEDs, PWM, Transistoren)
  - Solar-Powerbank (Solarzelle, Akku, Regler)
  - Verstärker-Box (Wechselstrom, Filter, Verstärker)
- **Labor** zum freien Experimentieren und **Formel-Lexikon**.

## Technik

Eine einzige `index.html` ohne Build-Schritt. Der Fortschritt wird im `localStorage` des Browsers gespeichert.
