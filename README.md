<h1 align="center">⛰️ SlopeMonitor — HackaTruck (IoT & Mobile)</h1>

<p align="center">
  Sistema IoT completo para monitoramento em tempo real de encostas e prevenção de deslizamentos.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SwiftUI-iOS_App-F05138?style=flat-square&logo=swift&logoColor=white" />
  <img src="https://img.shields.io/badge/MapKit-Geolocation-007AFF?style=flat-square&logo=apple&logoColor=white" />
  <img src="https://img.shields.io/badge/Arduino-Firmware-00979D?style=flat-square&logo=arduino&logoColor=white" />
  <img src="https://img.shields.io/badge/Node--RED-Middleware-8F0000?style=flat-square&logo=nodered&logoColor=white" />
  <img src="https://img.shields.io/badge/IoT-Sensores-555?style=flat-square" />
  <img src="https://img.shields.io/badge/HackaTruck-Apple_|_IBM-333?style=flat-square&logo=apple&logoColor=white" />
</p>

---

## 💡 Sobre o Projeto

O **SlopeMonitor** é uma solução completa de engenharia de software e IoT voltada ao monitoramento contínuo de encostas e taludes em áreas de risco geológico, desenvolvido durante o programa de capacitação tecnológica **HackaTruck** (parceria Apple, IBM e Instituto Eldorado).

O sistema integra sensores físicos de inclinação/movimento, um middleware de eventos e um aplicativo mobile iOS nativo desenvolvido em **SwiftUI com integração de Mapas (MapKit)** e sistema de alertas em tempo real.

### 🌟 Destaques para Recrutadores & Engenharia

- **Arquitetura End-to-End**: Integração completa entre camada de hardware (Embedded C++), barramento/gateway (Node-RED/JSON) e camada de apresentação mobile (SwiftUI/iOS).
- **Mobile Moderno**: Aplicativo iOS utilizando arquitetura MVVM, SwiftUI reativo, MapKit para geolocalização dos sensores e central de notificações de risco.
- **Impacto Social & ESG**: Tecnologia aplicada à segurança pública e mitigação de desastres naturais.
- **Hackathon & Entrega Ágil**: Concebido, prototipado e entregue dentro do ecossistema HackaTruck.

---

## ⚙️ Arquitetura do Sistema

```mermaid
flowchart LR
    subgraph Hardware ["📡 Camada de Aquisição (IoT)"]
        A[Sensores de Inclinação] --> B[Microcontrolador / Firmware C++]
    end
    subgraph Gateway ["🔄 Camada de Middleware"]
        B -->|Transmissão de Telemetria| C[Node-RED Gateway]
        C --> D[Processamento de Regras & Limiares]
    end
    subgraph Mobile ["📱 Camada de Apresentação (iOS)"]
        D -->|API / WebSocket / MQTT| E[SlopeMonitor iOS App]
        E --> F[Dashboard de Sensores & Alertas MapKit]
    end
```

---

## 🏗️ Estrutura do Repositório

```text
SlopeMonitor-IoT/
├── ios-app/                   # Aplicativo Mobile iOS em SwiftUI
│   ├── BrunoAPP.xcodeproj/    # Configuração e build do projeto Xcode
│   └── BrunoAPP/              # Código-fonte Swift (MVVM)
│       ├── ContentView.swift      # Estrutura de navegação principal
│       ├── MapView.swift          # Visualização geográfica (MapKit)
│       ├── SensorView.swift       # Dashboard e status dos sensores
│       ├── NotificationView.swift # Histórico e alertas de risco
│       ├── LoginView.swift        # Autenticação de usuários/operadores
│       └── ViewModel.swift        # Gerenciamento de estado e regras de UI
├── firmware/                  # Código embarcado do hardware
│   └── firmware_slope_monitor.ino # Leitura e envio de dados telemétricos
├── gateway-middleware/        # Integração e orquestração de dados
│   ├── node-red_slope-monitor.json # Fluxos de processamento no Node-RED
│   └── slope_monitor.json          # Configurações do monitor
└── README.md
```

---

## 🚀 Componentes Técnicos

### 1. 📱 Aplicativo Mobile (`/ios-app`)
- Desenvolvido nativamente para iOS com **SwiftUI**.
- **MapKit**: Mapeamento interativo para localização espacial dos sensores em encostas.
- **Gerenciamento de Estado**: Padrão MVVM com ViewModels reativos para atualização em tempo real das métricas de inclinação.
- **Sistema de Notificações**: Alertas visuais e pop-ups configurados para limiares críticos de segurança.

### 2. 🔄 Gateway & Middleware (`/gateway-middleware`)
- Fluxos construídos com **Node-RED** para ingestão e transformação contínua de telemetria.
- Roteamento de eventos e despacho de mensagens para a camada consumidora.

### 3. 📡 Firmware Embarcado (`/firmware`)
- Implementação em **C/C++ (Arduino framework)** para leitura contínua de sensores analógicos/digitais de inclinação.
- Tratamento básico de sinal e empacotamento de dados para envio ao gateway.

---

## 🛠️ Tecnologias e Ferramentas

| Domínio | Tecnologias |
| :--- | :--- |
| **Mobile** | Swift, SwiftUI, MapKit, Xcode |
| **IoT & Firmware** | C/C++, Arduino IDE, Sensores de Inclinação/Acelerômetro |
| **Middleware & Dados** | Node-RED, JSON, REST/MQTT protocols |
| **Metodologia** | Design Thinking, Prototipagem Rápida, Git/GitHub |

---

## 📚 Competências e Aprendizados

- Desenvolvimento nativo Apple com boas práticas de **SwiftUI** e componentes de mapas.
- Arquitetura de sistemas distribuídos voltados para **Internet das Coisas (IoT)**.
- Tratamento e orquestração de dados de telemetria em tempo real com **Node-RED**.
- Trabalho em equipe multidisciplinar sob prazo competitivo de hackathon.

---

## 👥 Sobre o HackaTruck MakerSpace

O **HackaTruck** é um projeto itinerante de capacitação prática em tecnologias disruptivas mantido pelo **Instituto de Pesquisas Eldorado** em parceria com a **Apple** e **IBM**, focado no desenvolvimento de software móvel (iOS), computação em nuvem e IoT em universidades de excelência no Brasil.

---

<p align="center">
  Desenvolvido por <a href="https://github.com/Pedrosasouza"><strong>Pedro Santos Souza</strong></a> · USP São Carlos
</p>
