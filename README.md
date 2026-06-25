# Magic: The Gathering - Mana Color Classification

Este projeto apresenta um sistema para **classificação da cor de mana de cartas de Magic: The Gathering** a partir de imagens, utilizando técnicas de **Processamento Digital de Imagens**, **Visão Computacional** e **Deep Learning**.

O trabalho foi desenvolvido como atividade da disciplina de **Processamento Digital de Imagens**.

---

## Objetivo

O objetivo deste projeto é identificar automaticamente a **cor de mana predominante** de uma carta de *Magic: The Gathering* a partir de sua imagem.

A proposta combina técnicas de:

* pré-processamento de imagens;
* extração de região de interesse (ROI);
* segmentação baseada em cor no espaço HSV;
* classificação com aprendizado de máquina / deep learning.

---

## Classes consideradas

O sistema foi desenvolvido para classificar as cartas nas seguintes cores de mana:

* **White**
* **Blue**
* **Black**
* **Red**
* **Green**

---

## Etapas do projeto

O projeto está organizado em três notebooks principais:

### 1. `magic_pdi.ipynb`

Notebook relacionado às etapas iniciais do projeto, envolvendo a preparação e organização dos dados utilizados no processo de classificação.

### 2. `processo.ipynb`

Notebook responsável pelo **pré-processamento das imagens**, incluindo operações como:

* leitura das imagens;
* conversão de cores;
* extração da **Região de Interesse (ROI)**;
* segmentação baseada em cor;
* preparação das imagens para as próximas etapas do projeto.

### 3. `cl_segmentado.ipynb`

Notebook destinado à etapa de **classificação das imagens segmentadas**, utilizando os dados processados anteriormente para identificar a cor de mana da carta.

---

## Técnicas e ferramentas utilizadas

* **Python**
* **OpenCV**
* **NumPy**
* **Matplotlib**
* **Scikit-learn**
* **TensorFlow / Keras** *(caso tenha sido utilizado no notebook de classificação)*

---

## Estrutura do repositório

```bash
mtg-mana-color-classification/
│
├─ notebooks/
│   ├─ magic_pdi.ipynb
│   ├─ processo.ipynb
│   └─ cl_segmentado.ipynb
└─ README.md
```

---

## Como executar

### 1) Clone este repositório

```bash
git clone https://github.com/wanessahelena/mtg-mana-color-classification.git
```

### 2) Acesse a pasta do projeto

```bash
cd mtg-mana-color-classification
```

### 3) Abra os notebooks

Os notebooks podem ser executados em:

* **Jupyter Notebook**
* **JupyterLab**
* **Google Colab**

---

## Contexto acadêmico

Este projeto foi desenvolvido como **trabalho da disciplina de Processamento Digital de Imagens**, com o objetivo de aplicar, na prática, conceitos de:

* processamento de imagens;
* segmentação;
* extração de características;
* classificação de imagens.

---

## Autoria

Projeto desenvolvido por **Wanessa Helena** como trabalho da disciplina de **Processamento Digital de Imagens**.
