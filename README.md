# 🧠 Simulação do Controlador Fuzzy — Climatizador Inteligente
 
Simulação em Python do motor de inferência fuzzy implementado no ESP32 do projeto **Climatizador Inteligente**, desenvolvida como parte de Trabalho de Conclusão de Curso.
 
Compatível com **Google Colab** — sem necessidade de instalação local.
 
---
 
## 📌 Descrição
 
Este repositório replica fielmente o comportamento do controlador fuzzy embarcado no ESP32, permitindo:
 
- Visualizar as **funções de pertinência** de todas as variáveis de entrada e saída
- Simular decisões do sistema com valores de teste configuráveis
- Visualizar o **centroide de defuzzificação** de cada saída
- Explorar a **superfície de controle 3D** do sistema
- Validar o comportamento do controlador com múltiplos cenários pré-definidos
O motor fuzzy implementado é do tipo **Mamdani** com **defuzzificação por centroide**, com 4 entradas, 2 saídas e 15 regras de inferência — idêntico ao implementado em C++ na biblioteca eFLL para ESP32.
 
---
 
## 🎯 Variáveis do sistema
 
### Entradas
 
| Variável | Faixa | Fonte (hardware) | Termos |
|---|---|---|---|
| Erro de temperatura | −5 a +5 °C | Setpoint − DHT22 | Quente / Conforto / Frio |
| Tendência de variação | −2 a +2 °C | Variação entre leituras | Diminuindo / Estável / Aumentando |
| Umidade relativa | 0 a 100 % | DHT22 | Seca / Ideal / Úmida |
| Temperatura corporal | 30 a 38 °C | MLX90614 (IR) | Fria / Neutra / Quente |
 
### Saídas
 
| Variável | Faixa | Atuador | Termos |
|---|---|---|---|
| Temperatura do AC | 16 a 30 °C | LED IR → Ar-condicionado | Frígido / Moderado / Econômico |
| Velocidade do ventilador | 0 a 100 % | Módulo relé (3 canais) | Desligado / Baixa / Média / Alta |
 
---
 
## 📊 Gráficos gerados
 
| Seção | Visualização |
|---|---|
| Painel de pertinências | Grade 2×3 com as 6 variáveis e seus termos linguísticos |
| Centroide manual | Área fuzzy agregada com linha vermelha no ponto defuzzificado |
| Visualização nativa | `Consequent.view(sim=simulador)` do scikit-fuzzy |
| Superfície 3D | AC em função de Erro × Umidade (tendência e corpo fixos) |
| Tabela de cenários | 5 cenários pré-definidos com entradas e saídas comparadas |
 
---
 
## 🚀 Como executar no Google Colab
 
### Opção 1 — Upload direto
 
1. Acesse [colab.research.google.com](https://colab.research.google.com)
2. Clique em **Arquivo → Fazer upload de notebook** (ou use **Abrir → GitHub** e cole a URL deste repositório)
3. Na primeira célula, instale a dependência:
```python
!pip install scikit-fuzzy
```
 
4. Execute todas as células em sequência
### Opção 2 — Clonar e executar localmente
 
```bash
git clone https://github.com/andremartins/climatizador-fuzzy-simulacao.git
cd climatizador-fuzzy-simulacao
pip install scikit-fuzzy matplotlib numpy
python Simulacao_Fuzzy_Colab.py
```
 
---
 
## 📦 Dependências
 
| Biblioteca | Versão recomendada | Instalação |
|---|---|---|
| `scikit-fuzzy` | ≥ 0.4.2 | `pip install scikit-fuzzy` |
| `numpy` | ≥ 1.21 | Incluído no Colab |
| `matplotlib` | ≥ 3.4 | Incluído no Colab |
 
> No Google Colab apenas `scikit-fuzzy` precisa ser instalado manualmente — as demais já estão disponíveis no ambiente padrão.
 
---
 
## ⚙️ Como personalizar a simulação
 
Para testar com valores diferentes, localize a **Seção 6** do script e altere os valores de entrada:
 
```python
# Altere estes valores conforme o cenário desejado
val_erro      = -2.0   # negativo = quente | positivo = frio
val_tendencia =  0.5   # positivo = subindo | negativo = caindo
val_umidade   = 85     # % de umidade relativa
val_corpo     = 35.5   # °C temperatura superficial
```
 
Os 5 cenários de validação da **Seção 10** também podem ser expandidos com novos casos:
 
```python
cenarios.append({
    "nome": "Meu cenário personalizado",
    "erro": -1.5,
    "tendencia": 0.2,
    "umidade": 60,
    "corpo": 35.0
})
```
 
---
 
## 📋 Regras de inferência implementadas
 
| # | Antecedente (SE) | AC (ENTÃO) | Ventilador (E) |
|---|---|---|---|
| 1 | Erro = Quente E Umidade = Úmida | Frígido | Alta |
| 2 | Erro = Quente E Umidade = Ideal | Moderado | Média |
| 3 | Erro = Quente E Corpo = Quente | Frígido | Alta |
| 4 | Erro = Quente E Tendência = Aumentando | Frígido | Média |
| 5 | Erro = Quente E Umidade = Seca | Moderado | Baixa |
| 6 | Erro = Conforto E Tendência = Estável E Corpo = Neutra | Econômico | Desligado |
| 7 | Erro = Conforto E Umidade = Úmida | Moderado | Baixa |
| 8 | Erro = Conforto E Corpo = Quente | Econômico | Baixa |
| 9 | Erro = Conforto E Tendência = Aumentando | Moderado | Baixa |
| 10 | Erro = Conforto E Umidade = Seca | Econômico | Desligado |
| 11 | Erro = Frio | Econômico | Desligado |
| 12 | Corpo = Fria | Econômico | Desligado |
| 13 | Tendência = Diminuindo E Erro = Conforto | Econômico | Desligado |
| 14 | Umidade = Úmida E Corpo = Quente | — | Alta |
| 15 | Umidade = Seca E Corpo = Neutra | — | Desligado |
 
> As mesmas 15 regras estão implementadas em C++ no arquivo `src/FuzzyLogica.cpp` do repositório do firmware.
 
---
 
## 🔗 Repositório relacionado
 
Firmware completo do ESP32 (mestre + escravo ESP-NOW):  
👉 [climatizador-inteligente-esp32](https://github.com/andremartins/climatizador-inteligente-esp32)
 
---
 
## 👤 Autor
 
**André Athaydes Martins**  
Trabalho de Conclusão de Curso — Técnico em Eletrotécnica  
2026
 
---
 
## 📄 Licença
 
Este projeto é de uso acadêmico e está disponível sob a licença [MIT](LICENSE).
