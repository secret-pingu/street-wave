gameplay waves
flowchart TD
    A[Start Game] --> B[Start Wave]
    B --> C[Vijanden Spawnen]
    C --> D[Speler Vecht]
    D --> E{Alle vijanden verslagen?}
    E -- Nee --> D
    E -- Ja --> F[Upgrade Keuze]
    F --> G[Volgende Wave]
    G --> B
    D --> H{Speler HP = 0?}
    H -- Ja --> I[Game Over]

upgrades
flowchart TD
    A[Wave Beëindigd] --> B[Toon Upgrade Menu]
    B --> C{Speler kiest upgrade}
    C --> D[Upgrade 1<br/>Meer Damage]
    C --> E[Upgrade 2<br/>Meer Health]
    C --> F[Upgrade 3<br/>Snellere Aanvallen]
    C --> G[Upgrade 4<br/>Snellere Beweging]
    D --> H[Upgrade Toegepast]
    E --> H
    F --> H
    G --> H
    H --> I[Start Volgende Wave]
