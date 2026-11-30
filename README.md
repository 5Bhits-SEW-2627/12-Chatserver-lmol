# TLS-Chat (Socketserver)

Ein Chatserver in C# mit TLS-Verschlüsselung. Ein Server, beliebig viele Clients, Port `5000`.
Der Ablauf ist in [Dokumentation/Sequenzdiagramm.md](Dokumentation/Sequenzdiagramm.md) beschrieben.

## Voraussetzungen

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- OpenSSL (ist bei Git für Windows dabei und läuft in der **Git Bash**)

## 1. Zertifikat erstellen

Das Zertifikat ist **nicht im Repository**, weil es den privaten Schlüssel enthält.
Jeder muss sein eigenes erzeugen. Im Hauptordner des Projekts in der Git Bash ausführen:

```bash
# Schlüssel + selbstsigniertes Zertifikat (1 Jahr gültig, CN=localhost)
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -config openssl.cnf \
  -keyout Server.cs/server.key -out Server.cs/server.crt

# Beides in eine server.p12 packen – dabei wird ein Passwort abgefragt
openssl pkcs12 -export \
  -inkey Server.cs/server.key -in Server.cs/server.crt \
  -out Server.cs/server.p12
```

Das Passwort, das du hier vergibst, brauchst du beim Start des Servers.
Die `server.p12` wird beim Bauen automatisch neben die `.dll` kopiert.

## 2. Starten

```bash
dotnet run --project Server.cs
```

**Server:** `s` eingeben, dann einen Benutzernamen und das Passwort der `server.p12`.
Was du danach eintippst, geht an alle Clients.

**Client:** Programm ein zweites Mal starten, `c` eingeben, dann die IP-Adresse des Servers
(Enter = `localhost`) und einen Benutzernamen. Mit `/quit` beenden.

> Hinweis: Der Client prüft das Serverzertifikat nicht, weil es selbstsigniert ist.
> Das ist nur für Testzwecke gedacht.
