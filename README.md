<img width="100%" src="./assets/header.svg" alt="Edge AI GPS Spoofing Header"/>

<div align="center">

![Edge AI](https://img.shields.io/badge/Edge%20AI-Embedded%20ML-0D80BF?style=for-the-badge&logo=nvidia&logoColor=white)
![GNSS Security](https://img.shields.io/badge/GNSS-GPS%20Spoofing-0A0A0A?style=for-the-badge&logo=satellite&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Hardware-Jetson%20%7C%20Raspberry%20Pi-0B4F7A?style=for-the-badge&logo=raspberrypi&logoColor=white)
![Review](https://img.shields.io/badge/Revis%C3%A3o-2022--2026%20(6%20Estudos)-00A8E8?style=for-the-badge)

<br/>

📄 **[Acessar Guia de Apresentação e Síntese (PDF)](./guia_apresentacao_gps_spoofing.pdf)**

</div>

---

# Machine Learning na Borda para Detecção de GPS Spoofing: Uma Revisão sobre Viabilidade e Desempenho

**Autores:** Ana Clara R. Paz, Luis Francisco Brum Gomes, Paulo Cesar Pereira Dias Junior  
**Instituição:** Universidade Federal do Pampa (UNIPAMPA) — Campus Alegrete, RS

---

## Resumo

Este trabalho apresenta uma **revisão exploratória da literatura**, abrangendo **seis estudos publicados entre 2022 e 2026**, sobre o uso de **Aprendizado de Máquina na borda (Edge AI)** para detectar ataques de falsificação de GPS (*spoofing*) em drones (VANTs) e sistemas embarcados.

O estudo analisa:
1. **Arquiteturas de Machine Learning** (modelos clássicos baseados em árvores vs. redes neurais profundas);
2. **Fusão multisensorial** (camada física de radiofrequência — SNR, C/N0, Doppler — combinada com telemetria inercial IMU);
3. **Viabilidade computacional em hardware embarcado** (latência de inferência, consumo energético e validação em voo real).

> **Abstract:** *This paper presents an exploratory literature review of six studies published between 2022 and 2026 on the use of Machine Learning at the edge (Edge AI) to detect GPS spoofing attacks in UAVs and embedded systems. Results show that models achieve high accuracy (over 95%) and low latency (< 50 ms), capable of running in real-time on compact hardware (Raspberry Pi and NVIDIA Jetson), while highlighting that practical validations in real flights remain scarce and prone to false alarms.*

---

## Metodologia e Questões de Pesquisa

A revisão seguiu abordagem qualitativa e comparativa a partir de buscas no Google Acadêmico (indexando ScienceDirect, SpringerLink, MDPI/PMC, IEICE e arXiv):

```text
19 registros iniciais (sem duplicatas)  ──▶  13 estudos excluídos (CI/CE)  ──▶  6 estudos selecionados (2022–2026)
```

| Questão de Pesquisa | Objetivo Relacionado | Dados Extraídos |
| :---: | :--- | :--- |
| **QP1** | Mapear arquiteturas de ML para detecção de *spoofing* | Modelos clássicos (SVM, Árvores, XGBoost, RF) vs. Redes Profundas (CNN, LSTM, CNN-BiLSTM) e métricas |
| **QP2** | Investigar fusão de camada física (RF) + telemetria inercial | *Features* de sinal (SNR, C/N0, Doppler), sensores inerciais (IMU) e origem dos datasets |
| **QP3** | Avaliar viabilidade e custo computacional na borda | Plataforma (NVIDIA Jetson, Raspberry Pi), latência, potência (W) e validação em voo real |

---

## Principais Resultados

![Resumo de Desempenho e Latência](./charts/edge_ai_gps_spoofing_summary.png)

### Tabela 1 — Características e Desempenho dos Estudos Selecionados

| Estudo | Modelos | Dados e Features | Desempenho Reportado |
| :--- | :--- | :--- | :--- |
| **Sung et al. (2022)** | 1D CNN (ResNet) e SVM | SNR dos satélites (média, amplitude, dp); spoofer próprio | Precisão `1,00`, Recall `0,97`, F1 `0,99` (SVM RBF: Recall `0,85`) |
| **Qi et al. (2023)** | Árvore de Decisão e LSTM | GNSS, beacons Bluetooth e IMU; spoofing via SDR | F1 `> 0,92` (LSTM com janela de 10 amostras) |
| **Dasgupta et al. (2024)** | LSTM | Acelerômetro + giroscópio fundidos vs. GNSS (ambiente urbano) | Detecta *turn-by-turn*, *wrong turn* e deriva lenta (*slow-drift*) |
| **Badar et al. (2025)** | ANN, CNN e CNN-BiLSTM | 49 variáveis de logs de voo (GPS, IMU, magnetômetro, barômetro) | CNN-BiLSTM + ANOVA: Acurácia `99,25%`, F1 `99,26%` |
| **Wang et al. (2026)** | LSTM Incremental | Estatísticas de Doppler (média, dp, inclinação); base TEXBAT | Acurácia `> 98%` (`98,96%` no cenário 5) |
| **Gormus et al. (2026)** | XGBoost, Random Forest, CatBoost, ANN | Telemetria Pixhawk + NEO-M8N; ataques com HackRF One | Random Forest `97,72%`, XGBoost `96,4%`, CatBoost `93,24%` |

### Tabela 2 — Custo Computacional na Borda

| Estudo | Plataforma | Latência | Potência | Voo Real |
| :--- | :--- | :---: | :---: | :---: |
| **Sung et al. (2022)** | NVIDIA Jetson AGX Xavier e Jetson Nano | `28 a 47 ms` | `2,75 a 4,65 W` | ✅ Sim |
| **Gormus et al. (2026)** | Raspberry Pi integrado ao Pixhawk | `10 ms` (0,01 s) | Não reportada | ✅ Sim |
| **Wang et al. (2026)** | Notebook (GPU RTX 3050 Ti) | `7,93 ms / lote` | Não reportada | ❌ Não |

### Tabela 3 — Síntese Indicativa de Recomendações Práticas

| Cenário / Restrição | Família de Modelos | Configuração Sensorial |
| :--- | :--- | :--- |
| **Hardware restrito** *(ex.: Raspberry Pi)* | Árvores de decisão *(Random Forest, XGBoost)* | Telemetria heterogênea (GNSS + IMU) |
| **Plataforma com acelerador** *(ex.: NVIDIA Jetson)* | Redes profundas *(1D CNN, LSTM, CNN-BiLSTM)* | Camada física (SNR, Doppler) e/ou fusão IMU |
| **Ambiente controlado / visada limpa** | Modelos leves *(1D CNN, SVM, LSTM)* | Apenas camada física do receptor (SNR, C/N0, Doppler) |
| **Voo real com *multipath* e *slow-drift*** | Redes recorrentes *(LSTM)* ou *ensembles* de árvores | Fusão multisensorial (camada física RF + IMU) |

---

## Conclusões e Lacunas Identificadas

- **Viabilidade computacional comprovada:** todas as latências reportadas ficaram **abaixo de 50 ms**, compatíveis com receptores GNSS comerciais (1 a 10 Hz), operando abaixo de **5 W** em NVIDIA Jetson.
- **Modelos de árvores se destacam na borda:** Random Forest e XGBoost competem em acurácia (> 96%) com redes profundas exigindo menos memória RAM.
- **Principais lacunas para trabalhos futuros:** escassez de validações em voo real (apenas 2 de 6 estudos), ausência de datasets padronizados, falta de testes controlados de ablação (RF vs. RF + IMU) e desenvolvimento de mecanismos ativos de mitigação pós-detecção (*failsafe* e navegação inercial autônoma).

---

## Referências

- Badar et al. (2025). *DeepSpoofNet: a framework for securing UAVs against GPS spoofing attacks*. PeerJ Computer Science, 11:e2714.
- Dasgupta, S., Shakib, K. H., & Rahman, M. (2024). *Experimental validation of sensor fusion-based GNSS spoofing attack detection framework for autonomous vehicles*. arXiv:2401.01304.
- Gormus et al. (2026). *Real-time detection of GPS jamming and spoofing attacks on unmanned aerial vehicles using machine learning*. Computers & Industrial Engineering, 219:112207.
- Penev, V. (2026). *An innovative anti-spoofing algorithm with an onboard real-time simulation model of the aircraft*. Preprints.org, 202605.0482.
- Qi et al. (2023). *GNSS spoofing detection using multiple sensing devices and LSTM networks*. IEICE Transactions on Communications, E106-B(12):1372–1379.
- Sung et al. (2022). *GPS spoofing detection method for small UAVs using 1D convolution neural network*. Sensors, 22(23):9412.
- Wang et al. (2026). *Incremental learning-enhanced LSTM for spoofing detection in GNSS signals*. GPS Solutions, 30:32.
