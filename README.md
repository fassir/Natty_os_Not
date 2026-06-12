<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F9BD4,50:2E75B6,100:16265F&height=200&section=header&text=Natty%20or%20Not&fontSize=60&fontColor=ffffff&fontAlignY=38&desc=IA%20Generativa%20%E2%80%94%20Natural%20ou%20Gerado%3F%20Voc%C3%AA%20Decide&descAlignY=58&descSize=20&animation=fadeIn" />

<br/>

![IA Generativa](https://img.shields.io/badge/IA%20Generativa-Conteúdo-8B5CF6?style=for-the-badge&logo=openai&logoColor=white)
![Prompt Engineering](https://img.shields.io/badge/Prompt-Engineering-EC4899?style=for-the-badge&logo=sparkles&logoColor=white)
![Creative AI](https://img.shields.io/badge/Creative-AI%20Lab-06B6D4?style=for-the-badge&logo=magic&logoColor=white)

[![DIO](https://img.shields.io/badge/DIO-Bootcamp-orange?style=flat-square&logo=diode&logoColor=white)]()
[![Natty](https://img.shields.io/badge/Natty%20or%20Not-Desafio-red?style=flat-square)]()
[![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=flat-square)]()
[![Author](https://img.shields.io/badge/Autor-Fabio%20Piassi-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/fabio-piassi)

</div>

---

## 🌐 Sobre o Projeto

**Natty or Not** é um projeto de exploração criativa de **Inteligência Artificial Generativa**, inspirado no universo do fisiculturismo — onde "natty" (natural) significa sem substâncias artificiais. Aqui a pergunta é outra: **esse conteúdo foi criado por humano ou por IA?**

O projeto documenta de forma transparente e didática o processo de criação de conteúdo visual e textual com ferramentas de IA generativa, exibindo comparações entre o conteúdo original (humano) e o gerado por IA.

> "Na era da IA generativa, a linha entre 'natty' e 'not' ficou mais tênue do que nunca. Este projeto explora essa fronteira."

---

## 🎯 Objetivo

Explorar o potencial criativo das IAs generativas, documentando:

1. **Geração de imagens** — criação de conteúdo visual realista com IA
2. **Geração de texto** — narrativas e descrições com LLMs
3. **Engenharia de prompts** — técnicas para obter resultados de alta qualidade
4. **Comparação crítica** — análise entre criação humana e IA

---

## 🤖 Ferramentas de IA Generativa Exploradas

<div align="center">

| Ferramenta | Categoria | Uso no Projeto |
|:---:|:---:|:---|
| **ChatGPT / GPT-4** | LLM | Geração de textos, narrativas, descrições |
| **DALL·E / Midjourney** | Imagem | Criação de imagens realistas |
| **Stable Diffusion** | Imagem | Variações e estilos visuais |
| **Canva IA** | Design | Composição visual assistida |
| **Leonardo.ai** | Imagem | Imagens de alta fidelidade |

</div>

---

## 🗂️ Estrutura do Projeto

```
Natty_os_Not/
├── README.md           # Documentação e comparações
├── image0.png          # Conteúdo original / referência
├── image1.png          # Resultado gerado por IA (variação 1)
└── image2.png          # Resultado gerado por IA (variação 2)
```

---

## 🖼️ Galeria de Comparações

<details>
<summary>🔍 image0.png — Referência Original</summary>

```
Descrição: Imagem de referência utilizada como base para
os prompts de geração. Representa o ponto de partida
"natural" do processo criativo.

Análise:
• Composição: Orgânica, criada manualmente
• Estilo: Fotorrealista / ilustração base
• Uso: Input para engenharia de prompts
```

</details>

<details>
<summary>🤖 image1.png — Geração com IA (Variação 1)</summary>

```
Prompt utilizado:
"[descrição do prompt aplicado, estilo, iluminação,
  ângulo, qualidade, negative prompts]"

Ferramenta: DALL·E 3 / Midjourney / Stable Diffusion
Parâmetros: seed=XXXX, steps=30, cfg=7.5

Análise do Resultado:
• Fidelidade à referência: Alta/Média/Baixa
• Qualidade artística: ★★★★☆
• Artefatos detectados: Sim/Não
• Veredicto: "NOT" 🤖
```

</details>

<details>
<summary>🎨 image2.png — Geração com IA (Variação 2)</summary>

```
Prompt refinado (segunda iteração):
"[prompt melhorado após análise da variação 1]"

Técnicas aplicadas:
• Negative prompts para remover artefatos
• Inpainting para correções locais
• Style transfer para consistência visual

Análise do Resultado:
• Fidelidade à referência: Muito Alta
• Qualidade artística: ★★★★★
• Dificuldade de identificação: Extremamente difícil
• Veredicto: "NATTY?" 🤔
```

</details>

---

## 🧠 Engenharia de Prompts — Técnicas Utilizadas

```
┌────────────────────────────────────────────────────────┐
│               ANATOMIA DE UM BOM PROMPT                │
├────────────────────────────────────────────────────────┤
│                                                        │
│  [SUJEITO]   →  Descrição clara do objeto principal   │
│  [ESTILO]    →  Fotorrealista, anime, aquarela...     │
│  [AMBIENTE]  →  Luz, cenário, atmosfera               │
│  [QUALIDADE] →  8K, masterpiece, highly detailed      │
│  [NEGATIVO]  →  blurry, deformed, watermark...        │
│                                                        │
│  Exemplo:                                              │
│  "Professional portrait of a [subject],               │
│   studio lighting, photorealistic, 8k,                │
│   --neg: cartoon, blurry, lowres"                     │
│                                                        │
└────────────────────────────────────────────────────────┘
```

---

## 📊 Processo Criativo — Passo a Passo

```
ETAPA 1: ANÁLISE DA REFERÊNCIA
├── Identificar elementos visuais-chave
├── Mapear estilo, cores, composição
└── Definir objetivo da geração

ETAPA 2: ENGENHARIA DO PROMPT
├── Construir prompt base
├── Adicionar modificadores de qualidade
├── Definir negative prompts
└── Ajustar parâmetros (seed, steps, cfg)

ETAPA 3: GERAÇÃO E ITERAÇÃO
├── Primeira geração → análise crítica
├── Refinamento do prompt
├── Segunda geração → comparação
└── Seleção do melhor resultado

ETAPA 4: AVALIAÇÃO
├── Comparação lado a lado (natty vs not)
├── Identificação de artefatos de IA
├── Análise de fidelidade
└── Documentação dos aprendizados
```

---

## 🔬 Reflexões sobre IA Generativa

<details>
<summary>💡 Aprendizados do Projeto</summary>

### O que a IA faz bem:
- Geração de texturas e detalhes em alta resolução
- Variações criativas a partir de uma referência
- Estilos artísticos específicos com consistência
- Velocidade: imagens em segundos vs horas de trabalho manual

### Onde a IA ainda erra:
- Mãos e dedos (clássico artefato)
- Textos incorporados nas imagens
- Consistência em múltiplas gerações do mesmo sujeito
- Física e perspectiva em cenas complexas

### Implicações éticas:
- Direitos autorais de dados de treinamento
- Deepfakes e desinformação visual
- Impacto nos profissionais criativos
- Necessidade de literacia visual para o futuro

</details>

---

## 🌟 Contexto — Projeto DIO / Bootcamp IA

Este projeto foi desenvolvido como parte de um **bootcamp de Inteligência Artificial Generativa**, onde o desafio "Natty or Not" propõe que os participantes:

1. Escolham uma ou mais ferramentas de IA generativa
2. Criem conteúdo original (imagem, texto, áudio ou vídeo)
3. Documentem o processo de prompt engineering
4. Compartilhem os resultados com transparência
5. Reflitam sobre as implicações criativas e éticas

---

<div align="center">

## 👤 Autor

**Fabio Piassi**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Fabio%20Piassi-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/fabio-piassi)
[![GitHub](https://img.shields.io/badge/GitHub-fassir-181717?style=for-the-badge&logo=github)](https://github.com/fassir)

*Explorador de IA Generativa | Criativo Digital | Lifelong Learner*

</div>

---

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:16265F,50:2E75B6,100:1F9BD4&height=120&section=footer" />
