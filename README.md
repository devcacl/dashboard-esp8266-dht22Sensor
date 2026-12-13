# 🤖 Agente Reativo e Preditivo para Monitoramento de Temperatura e Umidade

Projeto acadêmico desenvolvido no **IFSULDEMINAS – Campus Machado**, integrando **hardware, software e inteligência artificial** para monitoramento ambiental em tempo real com capacidade **reativa e preditiva**.

---

## 📌 Informações Gerais

* **Disciplina:** Inteligência Artificial
* **Professor:** Matheus Eloy Franco
* **Semestre:** 2025 – II
* **Data de entrega:** 13/11/2025
* **Local:** Machado – Brasil

### 👨‍🎓 Estudantes

* Camilo Andrés Coronado León
* Victor Esteban Moncada Rodriguez

---

## 🚀 Como executar

Estrutura do repositório:

```
backend/    API Express (proxy do ThingSpeak + Supabase)
frontend/   Dashboard React
firmware/   Sketch Arduino do ESP8266 + DHT22
```

**Backend**

```bash
cd backend
cp .env.example .env   # preencha as chaves do ThingSpeak e do Supabase
npm ci
npm start
```

**Frontend**

```bash
cd frontend
npm ci
npm start
```

**Firmware:** copie `firmware/ESP8266-DHT22.v3/secrets.example.h` para `secrets.h`, preencha Wi‑Fi, ThingSpeak e Supabase e grave pelo Arduino IDE. O arquivo `secrets.h` não é versionado.


## ☁️ Deploy no Render

O repositório inclui um Blueprint (`render.yaml`) com dois serviços no plano gratuito: a API Express (`esp8266-dht22-api`, health check em `/health`) e o dashboard React como site estático (`esp8266-dht22-dashboard`). O firmware não é implantado.

1. No Render, escolha **New > Blueprint** e selecione este repositório (e a branch que contém o `render.yaml`).
2. Preencha as variáveis de ambiente que o Render pedir:
   - API: `THINGSPEAK_CHANNEL_ID`, `THINGSPEAK_READ_KEY`, `SUPABASE_URL`, `SUPABASE_KEY` (anon key, com RLS ativo) e `FRONTEND_URL` (URL do dashboard, ex.: `https://esp8266-dht22-dashboard.onrender.com`; vazia = qualquer origem).
   - Site estático: `REACT_APP_BACKEND_URL` (URL da API, ex.: `https://esp8266-dht22-api.onrender.com`).
3. Depois do primeiro deploy, copie a URL real da API no Render para `REACT_APP_BACKEND_URL` do site estático e refaça o deploy dele (o valor é embutido no build). Faça o mesmo com `FRONTEND_URL` na API se a URL do dashboard for diferente.

> Serviços web gratuitos dormem após 15 minutos sem tráfego; a primeira requisição depois disso pode levar cerca de um minuto.


## 📖 Introdução

Este projeto tem como objetivo o desenvolvimento de um **agente reativo inteligente**, capaz de monitorar **temperatura** e **umidade** do ambiente utilizando o microcontrolador **ESP8266** e o sensor **DHT22**.

O sistema coleta dados ambientais em tempo real e, com base nas percepções obtidas, toma decisões automáticas, como a geração de alertas quando os valores estão fora de intervalos ideais.

Além disso, foi implementado um **módulo de Machine Learning**, permitindo prever tendências futuras a partir de dados históricos, tornando o agente não apenas reativo, mas também **preditivo**.

### 🔗 Integração do Sistema

* **ESP8266 + DHT22** → Coleta e envio de dados
* **Supabase / ThingSpeak** → Armazenamento e visualização em nuvem
* **Nest.js + React** → Backend e dashboard interativo
* **Machine Learning (Regressão Linear)** → Predição de comportamento futuro

---

## 🧱 Descrição Geral do Sistema

O agente é composto pelos seguintes módulos:

* **Sensor DHT22:** Mede temperatura (°C) e umidade relativa (%)
* **ESP8266:** Processa leituras e envia via Wi‑Fi
* **Supabase:** Armazenamento em tempo real
* **ThingSpeak:** Backup e visualização pública
* **Backend (Nest.js / Node.js):** Comunicação e processamento de dados
* **Frontend (React):** Dashboard com gráficos e alertas
* **Módulo de Machine Learning:** Predição baseada em dados históricos

### 🔄 Fluxo de Funcionamento

```
Sensor → ESP8266 → Supabase / ThingSpeak → Backend → Dashboard + ML
```

---

## 🧩 PEAS do Agente Reativo

| Elemento        | Descrição                                                                  |
| --------------- | -------------------------------------------------------------------------- |
| **Performance** | Medir com precisão, enviar dados continuamente e gerar alertas automáticos |
| **Environment** | Ambiente interno com variações normais e Wi‑Fi disponível                  |
| **Actuators**   | Envio de dados e alertas no dashboard (possível acionamento físico)        |
| **Sensors**     | DHT22 conectado ao pino D3, leitura a cada 20 segundos                     |

---

## 🛰️ Funcionamento do Agente

1. O ESP8266 lê temperatura e umidade a cada 20 segundos
2. Os dados são enviados em JSON para:

   * **Supabase** (armazenamento com timestamp)
   * **ThingSpeak** (visualização gráfica)
3. O backend calcula médias e desvios
4. O frontend exibe dados e alertas automáticos

---

## 🔌 Código do ESP8266

O código foi desenvolvido em **C++ (Arduino)** utilizando as bibliotecas:

* `ESP8266WiFi.h`
* `DHT.h`
* `ThingSpeak.h`
* `ArduinoJson.h`
* `NTPClient.h`

### ⚙️ Principais Funções

* `setup()` – Inicialização do Wi‑Fi, sensor e NTP
* `loop()` – Leitura periódica e envio de dados
* `obtenerFechaHora()` – Formatação de data/hora ISO
* `enviarASupabase()` – Envio HTTP POST
* `enviarAThingSpeak()` – Atualização do canal

---

## 🖥️ Backend (Node.js / Express)

Funções principais:

1. Integração com **ThingSpeak**
   <img width="797" height="318" alt="image" src="https://github.com/user-attachments/assets/de6b982a-518b-49c4-9ee2-e0286c30b1d3" />

2. Integração com **Supabase**
   <img width="800" height="430" alt="image" src="https://github.com/user-attachments/assets/709c6b2a-356c-4df9-91a2-6dce7f9073a2" />

3. Sistema de alertas automáticos
   <img width="941" height="423" alt="image" src="https://github.com/user-attachments/assets/f18ffe17-30bf-424e-a728-88f0b8f0a806" />




### 🚨 Regras de Alerta

| Condição            | Alerta            |
| ------------------- | ----------------- |
| Temperatura < 15 °C | Baixa temperatura |
| Temperatura > 30 °C | Alta temperatura  |
| Umidade < 30 %      | Baixa umidade     |
| Umidade > 70 %      | Alta umidade      |

---

## 📊 Dashboard (React)

<img width="1392" height="479" alt="image" src="https://github.com/user-attachments/assets/70639637-3739-42d8-bfb5-d2a36abfb851" />
<img width="1396" height="624" alt="image" src="https://github.com/user-attachments/assets/08d36c8e-40ab-4929-a7e1-183b8578ac7f" />
<img width="1391" height="525" alt="image" src="https://github.com/user-attachments/assets/892e175b-2d80-4648-be40-d6863ad950d2" />

O dashboard apresenta:

* Gráficos em tempo real
* Tabelas com histórico de leituras
* Indicadores de alerta dinâmicos:

  * 🟢 Normal
  * 🟡 Aviso
  * 🔴 Crítico

---

## 🧮 Módulo de Predição com Machine Learning

<img width="1651" height="770" alt="image" src="https://github.com/user-attachments/assets/f8929da9-3f85-48c0-8a2c-7fbf9c98f0a9" />


Foi implementado um modelo de **Regressão Linear** para prever temperatura e umidade futuras.

### ⚙️ Funcionamento

1. Extração das últimas N leituras
2. Conversão do tempo em variável numérica
3. Treinamento do modelo
4. Geração das equações:

```
T_pred = aT * tempo + bT
H_pred = aH * tempo + bH
```

### 📈 Resultados

* Erro médio de temperatura: **< 1.5 °C**
* Erro médio de umidade: **< 3 %**

---

## 📈 Análise dos Resultados

* Leituras estáveis e baixa latência
* Temperatura média: **28–30 °C**
* Umidade média: **60–75 %**
* Alertas acionados corretamente em situações críticas

---

## 🤖 Comportamento do Agente

### 🔁 Reativo

* T > 30 °C → Alerta de calor
* T < 15 °C → Alerta de frio
* H > 70 % → Alerta de umidade alta
* H < 30 % → Alerta de umidade baixa

### 🔮 Preditivo

* Previsão(T) > 30 °C → Alerta preventivo
* Previsão(H) < 30 % → Alerta preventivo

---

## 🧾 Conclusão

O projeto demonstrou a construção de um **agente inteligente completo**, capaz de:

* Monitorar o ambiente em tempo real
* Reagir automaticamente a variações
* Armazenar dados na nuvem
* Antecipar comportamentos futuros com IA

É uma solução escalável, aplicável a **laboratórios, estufas, casas inteligentes e monitoramento ambiental**.

---

## 🔗 Tecnologias Utilizadas

| Categoria        | Tecnologia                                           |
| ---------------- | ---------------------------------------------------- |
| Hardware         | ESP8266 (NodeMCU), DHT22                             |
| Linguagem        | C++ (Arduino), JavaScript                            |
| Backend          | Node.js, Nest.js                                     |
| Frontend         | React.js                                             |
| Banco de Dados   | Supabase (PostgreSQL)                                |
| Machine Learning | Regressão Linear                                     |
| APIs             | ThingSpeak, Supabase REST                            |
| Protocolo        | HTTP / JSON                                          |
| Bibliotecas      | ESP8266WiFi, DHT, ArduinoJson, ThingSpeak, NTPClient |
