<sub>FOLHA DE DADOS · REV. 2026.12 · QUIXADÁ, CE</sub>

# Luís Eduardo

**`LEB-EC26`** — Engenheiro de Computação em formação para sistemas embarcados, backend e IA

> Construo sistemas que atravessam a pilha inteira: do sensor ligado no ESP32 até a API, o banco e a tela de quem usa.

---

### 1 · Características

- Projeta firmware para **ESP32** e **Raspberry Pi** com C, C++ e FreeRTOS
- Desenvolve backends em **Python** (FastAPI, Flask) com **PostgreSQL**
- Integra **visão computacional** e **IA assistiva** a produtos reais
- Entrega interfaces web em **React**, **Next.js** e PWA
- Coordena o setor de **Sistemas Embarcados** da AvanteTech Jr
- Opera com documentação, ADRs e critérios de aceite antes do código

### 2 · Descrição

Estudante de Engenharia de Computação na **UFC, Campus Quixadá**, técnico em Informática e ex-estagiário do IFCE, onde trabalhei num sistema de segurança embarcado com reconhecimento facial. Hoje divido o tempo entre a empresa júnior, onde lidero os projetos de hardware do laboratório, e produtos próprios que pretendo levar ao mercado.

Gosto de problema que pede as três camadas ao mesmo tempo: o dispositivo no mundo físico, o servidor que dá sentido aos dados e a interface que alguém vai usar todo dia.

### 3 · Configuração de pinos

```text
                ┌──────── U1 ─────────┐
 ESP32 · RPi  1 ┤ MCU             VCC ├ 12 curiosidade
    FreeRTOS  2 ┤ RTOS            API ├ 11 FastAPI · Flask
     MFRC522  3 ┤ RFID             DB ├ 10 PostgreSQL
     C · C++  4 ┤ FW              WEB ├ 9  React · Next.js
 Visão comp.  5 ┤ CV              LNG ├ 8  Python · TS · Java
Quixadá · CE  6 ┤ GND             CLD ├ 7  AWS · Cloudflare
                └─────────────────────┘
                        LEB-EC26
```

| Pino | Nome | Função |
|:---:|:---|:---|
| 1–5 | `MCU` `RTOS` `RFID` `FW` `CV` | Lado físico: microcontroladores, leitura de cartões, firmware e visão |
| 7–11 | `CLD` `LNG` `WEB` `DB` `API` | Lado lógico: nuvem, linguagens, interface, dados e serviços |
| 6 | `GND` | Referência. Tudo parte de Quixadá, no sertão central do Ceará |
| 12 | `VCC` | Alimentação. Sem ela nenhum outro pino funciona |

### 4 · Diagrama de blocos funcional

```mermaid
flowchart LR
    S["Sensores<br/>RFID · câmera"] --> M["ESP32<br/>FreeRTOS"]
    M -->|"Wi-Fi / HTTP"| A["API<br/>FastAPI · Flask"]
    A --> D[("PostgreSQL")]
    A <--> I["IA<br/>visão · assistente"]
    A --> U["Interface<br/>React · Next.js · PWA"]
```

<sub>O caminho que a maioria dos meus projetos percorre: dado capturado no hardware, tratado no servidor e entregue numa tela.</sub>

### 5 · Aplicações típicas

| Projeto | Domínio | Pilha | Estado |
|:---|:---|:---|:---|
| [**O Razão**](https://github.com/Eduardoe239/razao) | Gestão financeira PF e PJ com IA assistiva | TypeScript · React · PWA | 🟡 Alpha |
| [**Acurix Edge**](https://github.com/Eduardoe239/Acurix_Edge) | Inspeção visual na linha de produção, na borda | ESP32 · Python · Next.js | 🟡 MVP |
| [**Avante Almoxarifado**](https://github.com/Eduardoe239/AvanteAlmoxarifado) | Estoque e empréstimos do laboratório | FastAPI · Next.js · Linux | 🟡 Em desenvolvimento |
| **Avante Ponto** | Ponto eletrônico por RFID com relatórios no Drive | ESP32 · MFRC522 · C++ | 🟢 Firmware em teste |
| **Avante Porta** | Acesso à sala com o cartão do RU e aviso de disponibilidade | Embarcado · RFID | ⚪ Redesenho |
| **Pista** | Tutor com IA para estudo guiado | Web · Gemini | 🟡 Em desenvolvimento |

<sub>Projetos sem link vivem em repositórios privados da AvanteTech Jr ou meus. Posso mostrar em uma conversa.</sub>

### 6 · Condições recomendadas de operação

| Parâmetro | Valor |
|:---|:---|
| Modalidade | Remoto, híbrido ou presencial em Quixadá |
| Idiomas | Português (nativo) · Inglês (intermediário) |
| Foco | Estágio em sistemas embarcados, backend ou IA |
| Ambiente ideal | Time que documenta, revisa código e entrega para usuário real |

### 7 · Histórico de revisões

| Revisão | Alteração |
|:---|:---|
| **2026** | Coordenação do setor de Sistemas Embarcados na AvanteTech Jr |
| **2026.02** | Início de Engenharia de Computação na UFC Quixadá |
| **2024.12** | Técnico em Informática pela EEEP Venceslau Vieira Batista |
| **2024.07** | Estágio no IFCE Boa Viagem: segurança embarcada com reconhecimento facial |

<sub>Certificações: AWS Academy Cloud · Huawei Talent · Google Análise de Dados</sub>

### 8 · Informações para contato

| Canal | Endereço |
|:---|:---|
| E-mail | [edsoubarbosa2008@gmail.com](mailto:edsoubarbosa2008@gmail.com) |
| LinkedIn | [in/luiseduardo1718](https://www.linkedin.com/in/luiseduardo1718/) |
| WhatsApp | [(88) 99492-1886](https://wa.me/5588994921886) |

> [!NOTE]
> Disponível para estágio. Se o seu problema pede hardware, backend ou IA, me escreve.

---

<details>
<summary><b>English version</b></summary>

<br>

<sub>DATASHEET · REV. 2026.12 · QUIXADÁ, BRAZIL</sub>

### Luís Eduardo · `LEB-EC26`

Computer Engineering student building embedded systems, backends and AI.

> I build systems that span the whole stack: from the sensor wired to an ESP32 up to the API, the database and the screen someone actually uses.

**Features**

- Firmware for **ESP32** and **Raspberry Pi** in C, C++ and FreeRTOS
- Backends in **Python** (FastAPI, Flask) with **PostgreSQL**
- **Computer vision** and **assistive AI** inside real products
- Web interfaces in **React**, **Next.js** and PWA
- Leads the **Embedded Systems** division at AvanteTech Jr, a student-run tech company
- Documentation, ADRs and acceptance criteria before code

**Description**

Computer Engineering student at the **Federal University of Ceará (UFC), Quixadá campus**, IT technician and former intern at IFCE, where I worked on an embedded security system with face recognition. I split my time between the student company, where I lead the lab's hardware projects, and my own products, which I intend to bring to market.

**Typical applications**

| Project | Domain | State |
|:---|:---|:---|
| [**O Razão**](https://github.com/Eduardoe239/razao) | Personal and business finance with assistive AI | Alpha |
| [**Acurix Edge**](https://github.com/Eduardoe239/Acurix_Edge) | Edge visual inspection for production lines | MVP |
| [**Avante Almoxarifado**](https://github.com/Eduardoe239/AvanteAlmoxarifado) | Lab inventory and equipment loans | In development |
| **Avante Ponto** | RFID time clock with reports on Google Drive | Firmware testing |
| **Avante Porta** | Room access with the university card | Redesign |
| **Pista** | AI tutor for guided study | In development |

**Recommended operating conditions**

| Parameter | Value |
|:---|:---|
| Work mode | Remote, hybrid or on-site in Quixadá |
| Languages | Portuguese (native) · English (intermediate) |
| Looking for | Internship in embedded systems, backend or AI |

**Contact:** [edsoubarbosa2008@gmail.com](mailto:edsoubarbosa2008@gmail.com) · [LinkedIn](https://www.linkedin.com/in/luiseduardo1718/) · [WhatsApp](https://wa.me/5588994921886)

</details>
