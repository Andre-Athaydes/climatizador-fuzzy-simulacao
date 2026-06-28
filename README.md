🧠 Simulação do Controlador Fuzzy — Climatizador Inteligente

Simulação em Python do motor de inferência fuzzy implementado no ESP32 do projeto Climatizador Inteligente, desenvolvida como parte de Trabalho de Conclusão de Curso.

Compatível com Google Colab — sem necessidade de instalação local.


📌 Descrição

Este repositório replica fielmente o comportamento do controlador fuzzy embarcado no ESP32, permitindo:


Visualizar as funções de pertinência de todas as variáveis de entrada e saída
Simular decisões do sistema com valores de teste configuráveis
Visualizar o centroide de defuzzificação de cada saída
Explorar a superfície de controle 3D do sistema
Validar o comportamento do controlador com múltiplos cenários pré-definidos


O motor fuzzy implementado é do tipo Mamdani com defuzzificação por centroide, com 4 entradas, 2 saídas e 15 regras de inferência — idêntico ao implementado em C++ na biblioteca eFLL para ESP32.


🎯 Variáveis do sistema

Entradas

VariávelFaixaFonte (hardware)TermosErro de temperatura−5 a +5 °CSetpoint − DHT22Quente / Conforto / FrioTendência de variação−2 a +2 °CVariação entre leiturasDiminuindo / Estável / AumentandoUmidade relativa0 a 100 %DHT22Seca / Ideal / ÚmidaTemperatura corporal30 a 38 °CMLX90614 (IR)Fria / Neutra / Quente

Saídas

VariávelFaixaAtuadorTermosTemperatura do AC16 a 30 °CLED IR → Ar-condicionadoFrígido / Moderado / EconômicoVelocidade do ventilador0 a 100 %Módulo relé (3 canais)Desligado / Baixa / Média / Alta


📊 Gráficos gerados

SeçãoVisualizaçãoPainel de pertinênciasGrade 2×3 com as 6 variáveis e seus termos linguísticosCentroide manualÁrea fuzzy agregada com linha vermelha no ponto defuzzificadoVisualização nativaConsequent.view(sim=simulador) do scikit-fuzzySuperfície 3DAC em função de Erro × Umidade (tendência e corpo fixos)Tabela de cenários5 cenários pré-definidos com entradas e saídas comparadas


🚀 Como executar no Google Colab

Opção 1 — Upload direto


Acesse colab.research.google.com
Clique em Arquivo → Fazer upload de notebook (ou use Abrir → GitHub e cole a URL deste repositório)
Na primeira célula, instale a dependência:


python!pip install scikit-fuzzy


Execute todas as células em sequência


Opção 2 — Clonar e executar localmente

bashgit clone https://github.com/andremartins/climatizador-fuzzy-simulacao.git
cd climatizador-fuzzy-simulacao
pip install scikit-fuzzy matplotlib numpy
python Simulacao_Fuzzy_Colab.py


📦 Dependências

BibliotecaVersão recomendadaInstalaçãoscikit-fuzzy≥ 0.4.2pip install scikit-fuzzynumpy≥ 1.21Incluído no Colabmatplotlib≥ 3.4Incluído no Colab


No Google Colab apenas scikit-fuzzy precisa ser instalado manualmente — as demais já estão disponíveis no ambiente padrão.




⚙️ Como personalizar a simulação

Para testar com valores diferentes, localize a Seção 6 do script e altere os valores de entrada:

python# Altere estes valores conforme o cenário desejado
val_erro      = -2.0   # negativo = quente | positivo = frio
val_tendencia =  0.5   # positivo = subindo | negativo = caindo
val_umidade   = 85     # % de umidade relativa
val_corpo     = 35.5   # °C temperatura superficial

Os 5 cenários de validação da Seção 10 também podem ser expandidos com novos casos:

pythoncenarios.append({
    "nome": "Meu cenário personalizado",
    "erro": -1.5,
    "tendencia": 0.2,
    "umidade": 60,
    "corpo": 35.0
})


📋 Regras de inferência implementadas

#Antecedente (SE)AC (ENTÃO)Ventilador (E)1Erro = Quente E Umidade = ÚmidaFrígidoAlta2Erro = Quente E Umidade = IdealModeradoMédia3Erro = Quente E Corpo = QuenteFrígidoAlta4Erro = Quente E Tendência = AumentandoFrígidoMédia5Erro = Quente E Umidade = SecaModeradoBaixa6Erro = Conforto E Tendência = Estável E Corpo = NeutraEconômicoDesligado7Erro = Conforto E Umidade = ÚmidaModeradoBaixa8Erro = Conforto E Corpo = QuenteEconômicoBaixa9Erro = Conforto E Tendência = AumentandoModeradoBaixa10Erro = Conforto E Umidade = SecaEconômicoDesligado11Erro = FrioEconômicoDesligado12Corpo = FriaEconômicoDesligado13Tendência = Diminuindo E Erro = ConfortoEconômicoDesligado14Umidade = Úmida E Corpo = Quente—Alta15Umidade = Seca E Corpo = Neutra—Desligado


As mesmas 15 regras estão implementadas em C++ no arquivo src/FuzzyLogica.cpp do repositório do firmware.




🔗 Repositório relacionado

Firmware completo do ESP32 (mestre + escravo ESP-NOW):

👉 climatizador-inteligente-esp32


👤 Autor

André Martins

Trabalho de Conclusão de Curso — Engenharia / Tecnologia

2025


📄 Licença

Este projeto é de uso acadêmico e está disponível sob a licença MIT.
