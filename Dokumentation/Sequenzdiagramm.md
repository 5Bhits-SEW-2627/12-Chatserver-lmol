# Sequenzdiagramm – TLS-Chat (Socketserver)

Ablauf des Programms `Server.cs/Program.cs` mit einem Server und zwei Clients (Alice und Bob).

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Benutzer (Server)
    participant S as Server<br/>(Main / Accept-Schleife)
    participant HA as HandleClient-Thread<br/>(Alice)
    participant HB as HandleClient-Thread<br/>(Bob)
    participant A as Client Alice
    participant B as Client Bob
    actor UA as Benutzerin Alice

    %% ---------- Serverstart ----------
    rect rgba(120,160,255,0.12)
    Note over Admin,S: Phase 1 – Serverstart
    Admin->>S: "s", Benutzername, Passwort
    S->>S: server.p12 laden (X509CertificateLoader)
    alt Passwort falsch
        S-->>Admin: "Zertifikat konnte nicht geladen werden"
    else Passwort richtig
        S->>S: TcpListener.Start() auf Port 5000
        S->>S: Thread ServerSendMessages starten
        S-->>Admin: "TLS-Server gestartet auf Port 5000"
    end
    end

    %% ---------- Verbindungsaufbau ----------
    rect rgba(120,220,150,0.12)
    Note over S,UA: Phase 2 – Client verbindet sich
    UA->>A: "c", IP-Adresse, Benutzername
    A->>S: TCP-Verbindung (Port 5000)
    S->>HA: AcceptTcpClient() → neuen Thread starten
    A->>HA: TLS-Handshake (AuthenticateAsClient)
    HA-->>A: Zertifikat + Schlüsselaustausch (AuthenticateAsServer)
    Note over A,HA: Ab hier ist alles verschlüsselt
    HA->>HA: Writer zur Liste clients hinzufügen (lock)
    A-->>UA: "TLS-Verbindung hergestellt"
    Note over B,HB: Bob verbindet sich genauso → eigener Thread HB
    end

    %% ---------- Nachricht von Client ----------
    rect rgba(255,200,100,0.14)
    Note over S,UA: Phase 3 – Alice schreibt eine Nachricht
    UA->>A: "Hallo"
    A->>HA: WriteLine("[Alice]: Hallo")
    HA->>HA: ReadLine() + auf Server-Konsole ausgeben
    HA->>HA: BroadcastMessage (an alle außer Absender)
    HA->>B: WriteLine("[Alice]: Hallo")
    Note right of B: Empfangs-Thread gibt<br/>die Nachricht aus
    end

    %% ---------- Nachricht vom Server ----------
    rect rgba(255,150,200,0.12)
    Note over Admin,B: Phase 4 – Server schreibt eine Nachricht
    Admin->>S: "Willkommen!" (Thread ServerSendMessages)
    S->>A: WriteLine("[Admin]: Willkommen!")
    S->>B: WriteLine("[Admin]: Willkommen!")
    end

    %% ---------- Verbindungsabbau ----------
    rect rgba(180,180,180,0.15)
    Note over S,UA: Phase 5 – Alice beendet mit /quit
    UA->>A: "/quit"
    A->>HA: Verbindung schließen
    HA->>HA: ReadLine() == null → Schleife endet
    HA->>HA: Writer aus clients entfernen (lock), Stream schließen
    HA-->>S: "Client hat die Verbindung beendet"
    end
```

## Kurz erklärt

| Nr. | Phase | Was passiert |
|---|---|---|
| 1 | Serverstart | Das Zertifikat wird mit dem Passwort geladen, dann wartet der Server auf Port 5000. |
| 2 | Verbindung | Jeder Client bekommt einen **eigenen Thread**. Der TLS-Handshake verschlüsselt die Verbindung. |
| 3 | Client-Nachricht | Der Thread des Absenders liest die Zeile und leitet sie an **alle anderen** Clients weiter. |
| 4 | Server-Nachricht | Der Thread `ServerSendMessages` schickt Eingaben am Server an **alle** Clients. |
| 5 | Abbau | Bei `/quit` (oder Verbindungsabbruch) wird der Client aus der Liste entfernt. |

Wenn stattdessen der **Server** beendet wird, liefert `ReadLine()` beim Client `null`, und der Client beendet sich automatisch.
