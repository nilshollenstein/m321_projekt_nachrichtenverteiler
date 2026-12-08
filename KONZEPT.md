# Idee
Ein Nachrichten Service, der je nach eingeloggter Person, die gewünschten Nachrichten sendet.

# Mitglieder
- Silas Mattle
- Nils Hollenstein
- Gioele Parisi

# Architektur
```mermaid
flowchart BT
    Browser["<b>Browser</b><br/>Nachrichtenwand"]

    subgraph System[" "]
        Gateway["<b>API Gateway</b><br/>Einziger Einstiegspunkt"]
        Frontend["<b>Frontend</b><br/>Darstellung der Nachrichten"]
        BFF["<b>Backend for Frontend</b><br/>Channel-Subscription anhand IP"]
        Redis["<b>Redis</b><br/>Pub/Sub Channels"]
        V1["<b>Verteiler 1</b><br/>Publiziert alle 3 Sekunden"]
        V2["<b>Verteiler 2</b><br/>Publiziert alle 3 Sekunden"]
    end

    Eureka["<b>Eureka</b><br/>Service Discovery"]
    Monitoring["<b>Monitoring</b><br/>Spring Boot Admin"]

    %% Weg der Nachricht (orange)
    V1 -->|Publish| Redis
    V2 -->|Publish| Redis
    Redis -->|Nachrichten| BFF
    BFF -->|Nachrichten| Frontend
    Frontend --> Gateway
    Gateway --> Browser

    %% Anfrage bzw. Zugriff (grau)
    Browser --> Gateway
    Gateway -->|Weiterleitung| Frontend
    Frontend -->|Anfrage mit IP| BFF
    BFF -->|Subscribe| Redis

    %% Registrierung bzw. Health-Check
    System -.-> Eureka
    Monitoring -.-> System

    classDef service fill:#3b2d80,stroke:#b9a7ff,color:#e4dcff
    classDef neutral fill:#444446,stroke:#cccccc,color:#ffffff
    classDef infra fill:#1f5a40,stroke:#7fe3b5,color:#c8f7df

    class Gateway,Frontend,BFF,V1,V2 service
    class Browser,Redis neutral
    class Eureka,Monitoring infra

    style System fill:none,stroke:#999999,stroke-dasharray:6 6

    linkStyle 0,1,2,3,4,5 stroke:#f5a054,stroke-width:2px
    linkStyle 6,7,8,9 stroke:#999999,stroke-width:2px
    linkStyle 10,11 stroke:#5fd3a0,stroke-width:2px
```

**Legende**
- ⚪ Graue Pfeile: Anfrage bzw. Zugriff
- 🟠 Orange Pfeile: Weg der Nachricht
- 🟢 Gestrichelte grüne Pfeile: Registrierung bzw. Health-Check (Services im Rahmen)
