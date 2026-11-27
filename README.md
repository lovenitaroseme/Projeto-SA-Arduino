# 🚗 Sistema de Controle de Estacionamento (SA - IoT)


Projeto desenvolvido para a **Situação de Aprendizagem (SA)** da disciplina de **IoT (Internet das Coisas)**, simulando o controle de entrada, saída e contagem de vagas de um estacionamento com capacidade máxima de **7 vagas** utilizando **Arduino Uno** e **Tinkercad**.


---


## 📋 Funcionalidades


**Detecção de entrada com sensor de luminosidade (LDR):** identifica quando um veículo bloqueia o feixe de luz/sensor (leituraLDR < 400), incrementando o contador de vagas ocupadas até o limite de **7**.
**Controle de saída via botão:** ao pressionar o botão de saída (com INPUT_PULLUP), decrementa o contador de vagas ocupadas (quando maior que 0), emite sinal sonoro de confirmação, abre a cancela e atualiza o visor.
**Display de 7 segmentos (Cátodo Comum):** exibe em tempo real a quantidade atual de veículos no estacionamento (0 a 7).
**Acionamento da cancela com servo motor:** abre a cancela ao liberar entrada ou saída e retorna à posição fechada após o tempo de passagem, com o **LED vermelho piscando** durante o fechamento.
**Sinalização visual e sonora:**
  * **LED Verde:** indica passagem liberada (cancela aberta).
  * **LED Vermelho:** indica cancela fechada/bloqueada e pisca durante o movimento de descida.
  * **Buzzer:** emite bipes distintos para entrada, saída e alerta de estacionamento lotado (3 bipes graves quando atinge 7 vagas).


---


## 🛠️ Componentes Utilizados


**1x** Arduino Uno
**1x** Micro Servo Motor (cancela)
**1x** Sensor LDR (divisor de tensão no pino analógico A0)
**1x** Display de 7 segmentos (**Cátodo Comum**)
**1x** Botão (push button) para saída
**1x** LED Vermelho + **1x** LED Verde
**1x** Buzzer
Resistores para proteção dos LEDs e segmentos do display, jumpers e protoboard
---


## 📌 Mapeamento de Pinos


| Componente | Pino Arduino | Observação |
| :--- | :--- | :--- |
| Buzzer | 2 | Saída digital (PWM / tone) |
| Botão de Saída | 3 | Ligado ao pino 3 e ao GND (INPUT_PULLUP) |
| Servo Motor (Cancela) | 4 | Controle angular (ANGULO_FECHADA / ANGULO_ABERTA) |
| LED Vermelho | 5 | Aceso quando fechado; pisca na descida da cancela |
| LED Verde | 6 | Aceso enquanto a cancela está aberta |
| Sensor LDR | A0 | Leitura analógica (limiar padrão: 400) |
| Display 7 Segmentos (C, E, D, G, F, B, A) | 7, 8, 9, 10, 11, 12, 13 | Configuração para **Cátodo Comum** |


---


## ⚙️ Como Testar no Tinkercad


1. Abra o circuito no **Tinkercad Circuits** com os componentes conectados conforme o mapeamento acima.
2. Cole o código .ino na aba de código e clique em **Iniciar simulação**.
3. Abra o **Monitor Serial** (9600 baud) para acompanhar as leituras do LDR.
4. **Simular entrada:** altere a luminosidade do LDR para abaixo do limiar (< 400) e depois retorne à luz para registrar a passagem do veículo.
5. **Simular saída:** pressione o botão conectado ao pino 3 para liberar a saída e reduzir a contagem.
6. **Simular lotação:** repita entradas até atingir **7** no display; novas tentativas de entrada mantêm a cancela fechada e acionam o aviso sonoro.


---


## 📂 Estrutura do Repositório


text
├── README.md                  # Documentação do projeto
└── controle_estacionamento.ino # Código-fonte em C++ para Arduino