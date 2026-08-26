<h1 align="center">⛰️ SlopeMonitor — HackaTruck</h1>

<p align="center">
  Sistema IoT para monitoramento de encostas em tempo real, desenvolvido durante o programa HackaTruck.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Swift-iOS_App-F05138?style=flat-square&logo=swift&logoColor=white" />
  <img src="https://img.shields.io/badge/Arduino-Firmware-00979D?style=flat-square&logo=arduino&logoColor=white" />
  <img src="https://img.shields.io/badge/Node--RED-Middleware-8F0000?style=flat-square&logo=nodered&logoColor=white" />
  <img src="https://img.shields.io/badge/IoT-Sensores-555?style=flat-square" />
  <img src="https://img.shields.io/badge/HackaTruck-Apple_|_IBM-333?style=flat-square&logo=apple&logoColor=white" />
</p>

---

## 💡 Sobre o Projeto

O **SlopeMonitor** é um sistema completo de monitoramento de encostas e taludes, desenvolvido durante o programa **HackaTruck** (parceria Apple, IBM e Instituto Eldorado). O projeto combina hardware (sensores IoT), middleware (Node-RED) e aplicativo mobile (iOS/Swift) para detectar e alertar sobre riscos de deslizamento em tempo real.

### Por que este projeto é relevante?

- **Impacto social** — prevenção de desastres naturais em áreas de risco
- **Arquitetura IoT completa** — do sensor físico ao app na mão do usuário
- **3 camadas integradas** — firmware + gateway + mobile app
- Desenvolvido em **hackathon** — demonstra trabalho em equipe e entrega sob pressão
- Programa **HackaTruck** — iniciativa reconhecida nacionalmente pela Apple e IBM

---

## ⚙️ Arquitetura

O sistema é composto por três camadas que se comunicam em tempo real:

```mermaid
flowchart LR
    subgraph Hardware
        A[Sensor de Inclinação] --> B[Arduino/ESP]
    end
    subgraph Middleware
        B -->|Dados via rede| C[Node-RED Gateway]
        C --> D[Processamento e Regras]
    end
    subgraph Mobile
        D -->|API/MQTT| E[App iOS - Swift]
        E --> F[Dashboard + Alertas]
    end
```

| Camada | Tecnologia | Responsabilidade |
|:-------|:-----------|:-----------------|
| **Firmware** | Arduino (C/C++) | Leitura de sensores e envio de dados |
| **Gateway** | Node-RED (JSON flows) | Roteamento, processamento e regras de alerta |
| **App Mobile** | Swift / Xcode (iOS) | Visualização dos dados e notificações ao usuário |

---

## 🏗️ Estrutura do Projeto

```
HackaTruck/
├── firmware/
│   └── firmware_slope_monitor.ino    # Código do microcontrolador
├── gateway-middleware/
│   ├── node-red_slope-monitor.json   # Flow principal do Node-RED
│   └── slope_monitor.json            # Configuração do monitor
├── BrunoAPP/
│   ├── BrunoAPP.xcodeproj/           # Projeto Xcode
│   └── BrunoAPP/                     # Código-fonte Swift do app iOS
└── README.md
```

---

## 🚀 Componentes

### 📡 Firmware (Arduino)
Código embarcado que roda no microcontrolador, responsável por:
- Leitura contínua dos sensores de inclinação/movimento
- Transmissão de dados para o gateway via rede

### 🔄 Gateway Middleware (Node-RED)
Camada intermediária que:
- Recebe dados dos sensores em tempo real
- Aplica regras de processamento e limiares de alerta
- Encaminha informações para o app mobile

### 📱 App iOS (Swift)
Aplicativo mobile que:
- Exibe dashboard com dados das encostas monitoradas
- Envia alertas e notificações de risco
- Interface intuitiva para visualização em tempo real

---

## 🛠️ Tecnologias Utilizadas

- **Swift** — App iOS nativo
- **Xcode** — IDE de desenvolvimento Apple
- **Arduino (C/C++)** — Firmware do microcontrolador
- **Node-RED** — Plataforma de automação e integração IoT
- **Sensores IoT** — Acelerômetro / sensor de inclinação

---

## 📚 Aprendizados

- Desenvolvimento de **aplicações IoT end-to-end** (hardware → middleware → mobile)
- Programação **iOS nativa** com Swift e Xcode
- Desenvolvimento de **firmware embarcado** para microcontroladores
- Integração de sistemas com **Node-RED** como gateway
- Trabalho em equipe em ambiente de **hackathon** com prazo curto
- Exposição ao ecossistema **Apple/IBM** no programa HackaTruck

---

## 👥 Contexto

Projeto desenvolvido durante o **HackaTruck MakerSpace** — programa itinerante de capacitação em tecnologia promovido pelo Instituto Eldorado em parceria com Apple e IBM. O programa percorre universidades brasileiras levando um laboratório móvel para ensino de desenvolvimento iOS, IoT e cloud computing.

---

## 📝 Licença

Este projeto é de uso acadêmico e pessoal.

---

<p align="center">
  Desenvolvido por <a href="https://github.com/Pedrosasouza"><strong>Pedro Santos Souza</strong></a> · USP São Carlos
</p>
