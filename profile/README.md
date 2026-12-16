# ⚛️ ProtonLabs

Where fundamental particles unite to form modern, event-driven PHP & Symfony architectures.

## 🔬 The Atomic Architecture

* **[Proton](https://github.com/proton-labs/proton)** – Core CQRS library (positively charged actions & commands).
* **[Neutron](https://github.com/proton-labs/neutron)** – Simple Event Store (immutable, neutral domain facts).
* **[Electron](https://github.com/proton-labs/electron)** – Reactive Saga & Process Manager orbiting around events.
* **[Atom](https://github.com/proton-labs/atom)** – Symfony bundle uniting all particles into one system.
* **[Molecule](https://github.com/proton-labs/molecule)** – Demo Symfony app built with Atom.

## ⚡ Particle Flow

```mermaid
flowchart LR
    M[🧪 Molecule<br/>Symfony App] -->|Commands| P((➕ Proton<br/>CQRS))
    P -->|Events| N((⚪ Neutron<br/>Event Store))
    N -->|Stream| E((➖ Electron<br/>Saga))
    E -->|New Commands| P

    subgraph Atom [⚛️ Atom - Symfony Bundle]
        P
        N
        E
    end
```

