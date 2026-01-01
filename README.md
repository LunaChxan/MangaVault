# 📚 MangaVault

MangaVault ist eine **Offline‑First Collection‑Tracking App** zum Verwalten von **Manga‑ und Blu‑Ray‑Sammlungen**.
Die App besteht aus einer **Android App (MAUI Blazor)**, einer **Blazor Web App** und einem **ASP.NET Core Backend**.

Das Ziel von MangaVault ist es, auch **ohne Internetverbindung** (z. B. im Buchladen) zuverlässig zu prüfen, ob ein Titel bereits in der eigenen Sammlung vorhanden ist – inklusive **Barcode‑Scan** und **automatischer Synchronisation**, sobald wieder Internet verfügbar ist.

---

## ✨ Features

* 📱 **Android App (MAUI Blazor)**

  * Offline nutzbar (SQLite)
  * Barcode‑Scanner zum Hinzufügen von Medien
  * Schnelle Suche im lokalen Bestand

* 🌐 **Web App (Blazor)**

  * Übersicht der kompletten Sammlung im Browser
  * Filter & Sortierung (Manga / Blu‑Ray / Serien)

* 🗄️ **Datenhaltung**

  * SQLite für Offline‑Modus
  * PostgreSQL als zentrale Datenbank
  * Automatische Synchronisation

* 🔄 **Offline‑First Synchronisation**

  * Lokale Änderungen werden zwischengespeichert
  * Sync bei bestehender Internetverbindung

---

## 🧱 Architekturübersicht

```
[ MAUI Blazor App ]
     │ SQLite (Offline)
     │ Barcode Scan
     ▼
[ ASP.NET Core Web API ]
     │ PostgreSQL
     ▼
[ Blazor Web App ]
```

---

## 🗂️ Projektstruktur

```
MangaVault.sln
│
├── MangaVault.Domain
│   ├── Entities
│   ├── Enums
│   └── ValueObjects
│
├── MangaVault.Application
│   ├── Interfaces
│   ├── DTOs
│   └── Services
│
├── MangaVault.Infrastructure
│   ├── SQLite
│   ├── PostgreSQL
│   └── EF Core Repositories
│
├── MangaVault.Api
│   └── ASP.NET Core REST API
│
├── MangaVault.Mobile
│   └── MAUI Blazor Android App
│
└── MangaVault.Web
    └── Blazor Web App
```

---

## 📦 Technologie‑Stack

| Bereich           | Technologie            |
| ----------------- | ---------------------- |
| Mobile App        | .NET MAUI Blazor       |
| Web App           | Blazor Server / WASM   |
| Backend           | ASP.NET Core Web API   |
| Offline DB        | SQLite                 |
| Zentrale DB       | PostgreSQL             |
| ORM               | Entity Framework Core  |
| Barcode Scan      | ZXing.Net.MAUI         |
| Authentifizierung | JWT / ASP.NET Identity |

---

## 📑 Datenmodell (Beispiel)

```csharp
public class CollectionItem
{
    public Guid Id { get; set; }
    public string Title { get; set; }
    public string Barcode { get; set; }
    public CollectionType Type { get; set; }
    public int? Volume { get; set; }
    public DateTime AddedAt { get; set; }
    public DateTime? LastSyncedAt { get; set; }
    public bool IsDirty { get; set; }
}
```

---

## 🔄 Synchronisationskonzept

### Upload (Client → Server)

* Alle lokal geänderten Einträge (`IsDirty = true`) werden gesendet
* Server erstellt oder aktualisiert Datensätze
* Server gibt Sync‑Timestamp zurück

### Download (Server → Client)

* Client fragt Änderungen seit letztem Sync ab
* Lokale SQLite‑Daten werden aktualisiert

**Kein Echtzeit‑Sync – bewusst einfach & stabil**

---

## 📸 Barcode‑Scanner

Die Android App nutzt **ZXing.Net.MAUI**:

* Scannen von ISBN / EAN / UPC
* Optionaler Lookup über externe APIs (z. B. Google Books)
* Automatisches Vorausfüllen von Titeln

---

## 🔐 Authentifizierung

* Benutzerkonten über ASP.NET Identity
* JWT Tokens für Mobile App
* Benutzerbezogene Sammlungen

---

## 🚀 Geplante Erweiterungen

* Serien‑Fortschrittsanzeige (vollständig / unvollständig)
* Statistiken & Diagramme
* Cover‑Bilder
* Cloud‑Backup
* iOS Support

---

## 🎯 Ziel des Projekts

MangaVault ist:

* ein **praxisnahes Softwareprojekt**
* ein **Offline‑First System mit Synchronisation**
* ein **sauberes Portfolio‑Projekt** für .NET / Mobile / Web

---

## 📜 Lizenz

MIT License

---

> Entwickelt mit ❤️ und .NET
