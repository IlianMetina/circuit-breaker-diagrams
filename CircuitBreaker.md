## Circuit fermé (CLOSED)

```mermaid

flowchart LR
    A[Application] --> B{"Circuit Breaker<br/>CLOSED"} 
    B --> C[Service]

    
    
```
## Circuit ouvert (OPEN)

```mermaid

flowchart LR
    G{"Circuit Breaker
    CLOSED"}
    A[Application] --> B{"Circuit Breaker<br/>OPEN"} --> D[Fallback]
    F{"Circuit Breaker
    HALF_OPEN"}
    B -.->|"❌"| C[Service]
    E[Tests] -.->|"Erreur(s)"| B
    E -->|"Success"| G
    F --> E
    B -.->|"After 10 seconds"| F
    
```

## Circuit à moitié ouvert (HALF_OPEN)

```mermaid

flowchart LR

    G{"Circuit Breaker
    CLOSED"}
    A[Application] --> B{"Circuit Breaker<br/>HALF_OPEN"} -.->|"❌"| D[Fallback]
    F{"Circuit Breaker
    OPEN"}
    B -.->|"❌"| C[Service]
    B --> E[Tests]
    E -->|"Success"| G
    E -->|"Error(s)"| F
    F -.->|"After 10 seconds"| B

```

## Cycle de vie simplifié

```mermaid

sequenceDiagram

    participant C@{"type" : "control"} as CLOSED
    participant O@{"type" : "boundary"} as OPEN
    participant H@{"type" : "entity"} as HALF_OPEN

C -->> O: Trop d'erreurs ou trop d'appels lents
O -->> H: Après le délai d'attente choisi
H -->> C: Quand les tests réussissent
H -->> O: Quand les tests échouent

```

## Exemple concret

```mermaid
architecture-beta
group api(cloud)[APIs]

service acc(server)[Accounts] in api
service loans(server)[Loans] in api
service client(internet)[Client]

acc:R --> L:loans
loans:R --> L:client


```

```json
{
    "accounts": [
        "..."
    ],
    "loans": [
        "..."
    ]
}
```


## Processus lorsque CircuitBreaker OPEN 

```mermaid
architecture-beta

group api(cloud)[APIs]

service acc(server)[Accounts] in api
service cb(server)[CircuitBreaker] in api 
service fb(disk)[Fallback] in api
service client(internet)[Client]

acc:R --> L:cb
cb:R --> L:fb
fb:R --> L:client

```