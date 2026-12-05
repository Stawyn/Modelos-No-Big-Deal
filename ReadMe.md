# RF-DETR Nano object detection study

This repository records a single-class computer vision experiment trained with Roboflow. The original dataset contains in-game screenshots from Roblox; the model is specific to that domain.

## Published evidence

| Artifact | What it contains |
| --- | --- |
| [Examples](Exemplos/) | Three screenshots showing the original experiment |
| [PyTorch checkpoint](Modelos/best.pt) | Training checkpoint artifact |
| [ONNX export](Modelos/best.onnx) | Model exported for ONNX runtimes |
| [TensorRT engine](Modelos/best.engine) | Serialized TensorRT artifact |

The original notes report **93.9% mAP@50**, **93.4% precision**, and **92.5% recall** for validation, from a dataset of 4,136 images with 828 assigned to validation. These are reported training-platform measurements. This repository does not include the underlying split files, training logs, or an evaluation script. Independent reproduction, runtime compatibility, and inference latency have not been established here.

## Original project notes (Portuguese)

## 🕵️ No Big Deal (Roblox) - Head Detection Model

![Roboflow](https://img.shields.io/badge/Roboflow-Model-purple)
![Model](https://img.shields.io/badge/Model-RF--DETR%20(Nano)-blue)
![Status](https://img.shields.io/badge/Status-Active-success)

Este repositório contém um modelo de Visão Computacional treinado para detectar a classe `cabeca` (cabeça dos jogadores) dentro do jogo **No Big Deal** no Roblox.

O projeto foi desenvolvido e treinado utilizando a plataforma [Roboflow](https://roboflow.com).

## 👀 Preview / Exemplos
Abaixo estão exemplos do modelo em funcionamento. As imagens originais podem ser encontradas na pasta [`Exemplos`](./Exemplos) deste repositório.

### Detecção em Jogo
![Exemplo de Detecção 1](Exemplos/Screenshot_3.png)

![Exemplo de Detecção 2](Exemplos/Screenshot_4.png)

![Exemplo de Detecção 3](Exemplos/Screenshot_5.png)

---

## 🎮 Sobre o Jogo
**Nome:** No Big Deal  
**Plataforma:** Roblox  
**Link do Jogo:** [Jogar Agora](https://www.roblox.com/games/18112334178/No-Big-Deal)

## 📊 Desempenho do Modelo (v9)

O modelo "TreinamentoFinal" (v9) apresentou resultados de alta precisão nos testes de validação.

| Métrica | Valor | Descrição |
| :--- | :---: | :--- |
| **mAP@50** | **93.9%** | Precisão Média (Mean Average Precision) |
| **Precision** | **93.4%** | Taxa de acerto nas detecções positivas |
| **Recall** | **92.5%** | Capacidade de encontrar todas as ocorrências |

> **Nota:** O modelo utiliza a arquitetura **RF-DETR (Nano)**, otimizada para inferência rápida.

## 📷 Detalhes do Dataset

*   **Total de Imagens:** 4.136
*   **Classes:** `cabeca`
*   **Distribuição:**
    *   Treino: 70% (2.896 imagens)
    *   Validação: 20% (828 imagens)
    *   Teste: 10% (412 imagens)

### Pré-processamento
As imagens foram submetidas aos seguintes processos antes do treinamento:
1.  **Auto-Orient:** Aplicado.
2.  **Resize:** 640x345 (Stretch/Fill com corte central).
3.  **Grayscale:** Aplicado (O modelo foi treinado em escala de cinza).
