# Aula 8 – Automação de Asilos com Arduino Uno

Projeto final que junta vários conceitos das aulas anteriores num sistema de automação para um asilo. Montado e simulado no Tinkercad Circuits.

O sistema reúne:

- **Porta automática** com sensor de proximidade (ultrassônico).
- **Iluminação por presença**: o LED acende quando alguém se aproxima.
- **Botão SOS** para chamar o cuidador.
- **Dois botões de emergência** que informam, no LCD, de onde veio o chamado (Q1 ou Q2).
- **Controle de temperatura** com sensor TMP36.
- **Mensagens no LCD**: café da manhã, almoço e recreação, alternando com a temperatura.

![Visão geral do projeto](Visao_Geral.png)

## O que você precisa

| Ref. | Qtd. | Componente |
|---|---|---|
| U1 | 1 | Arduino Uno R3 |
| – | 1 | Breadboard pequena |
| DIST1 | 1 | Sensor de distância ultrassônico (4 pinos) |
| S1, S2, S3 | 3 | Botão (pushbutton) |
| R1, R2, R3 | 3 | Resistor de 1 kΩ (pull-up dos botões) |
| D1, D2 | 2 | LED vermelho |
| R4, R5 | 2 | Resistor de 220 Ω (um para cada LED) |
| PIEZO1 | 1 | Piezo (buzzer) |
| U2 | 1 | Sensor de temperatura TMP36 |
| U4 | 1 | Display LCD 16x2 |

## Mapeamento de pinos

| Pino | Ligado a | Função |
|---|---|---|
| **2, 3, 4, 5** | LCD (D7, D6, D5, D4) | Dados do display |
| **11** | LCD (E / ENA) | Enable do display |
| **12** | LCD (RS) | Seleção de registrador do display |
| **6** | LED vermelho D1 (via R4) | Iluminação com presença |
| **7** | Sensor ultrassônico (TRIG) | Dispara o pulso |
| **8** | Sensor ultrassônico (ECHO) | Lê o eco |
| **9** | Botão | **SOS** |
| **10** | Botão | Emergência **Q1** |
| **13** | Botão | Emergência **Q2** |
| **A0** | LED vermelho D2 (via R5) | LED de emergência |
| **A1** | Piezo | Buzzer |
| **A2** | Saída (VOUT) do TMP36 | Leitura de temperatura |

### Detalhes da ligação

- **Botões:** cada um liga o pino ao **GND** quando pressionado. Cada pino tem um resistor de 1 kΩ para o **5V** (pull-up). No código, os pinos também usam `INPUT_PULLUP`, então a leitura é `LOW` com o botão apertado.
- **LCD:** alimentado pelo 5V e GND, com RS no 12, E no 11 e dados nos pinos 5, 4, 3 e 2 (D4 a D7).
- **LEDs:** pino → resistor de 220 Ω → LED → GND.
- **TMP36:** +VS no 5V, GND no GND e VOUT no A2.
- **Sensor ultrassônico:** VCC no 5V e GND no GND, TRIG no 7 e ECHO no 8.

## Código

```cpp
#include <LiquidCrystal.h>

// Configuração do LCD (usando pinos digitais)
LiquidCrystal lcd(12, 11, 5, 4, 3, 2); // RS, E, D4, D5, D6, D7

// Pinos dos componentes
const int trigPin = 7;
const int echoPin = 8;
const int sosButton = 9;
const int emergencyButton1 = 10;
const int emergencyButton2 = 13;
const int lightLed = 6;
const int emergencyLed = A0;
const int buzzer = A1;
const int tempSensor = A2;

// Variáveis globais
float temperature = 0;
bool isDoorOpen = false;
bool isLightOn = false;

void setup() {
  // Inicializa o LCD
  lcd.begin(16, 2);
  lcd.print("AutomacaoAsilo");
  delay(2000);
  lcd.clear();

  // Define os modos dos pinos
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(sosButton, INPUT_PULLUP);
  pinMode(emergencyButton1, INPUT_PULLUP);
  pinMode(emergencyButton2, INPUT_PULLUP);
  pinMode(lightLed, OUTPUT);
  pinMode(emergencyLed, OUTPUT);
  pinMode(buzzer, OUTPUT);

  // Mensagem inicial no LCD
  lcd.setCursor(0, 0);
  lcd.print("Iniciando...");
  delay(2000);
  lcd.clear();
}

void loop() {
  // Leitura da temperatura
  readTemperature();

  // Controle da porta automática
  controlAutomaticDoor();

  // Sistema de iluminação com sensor de presença
  controlLighting();

  // Botão SOS
  if (digitalRead(sosButton) == LOW) {
    triggerSOS();
  }

  // Botões de emergência
  checkEmergencyButtons();

  // Exibição de mensagens no LCD
  displayMessages();
}

void readTemperature() {
  int sensorValue = analogRead(tempSensor);
  temperature = (sensorValue * 5.0 / 1024) * 100; // Conversão para Celsius
}

void controlAutomaticDoor() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  long duration = pulseIn(echoPin, HIGH);
  float distance = duration * 0.034 / 2; // Calcula a distância em cm

  if (distance < 20 && !isDoorOpen) { // Se a distância for menor que 20 cm
    lcd.clear();
    lcd.print("Porta Aberta");
    isDoorOpen = true;
    delay(2000);
  } else if (distance >= 20 && isDoorOpen) {
    lcd.clear();
    lcd.print("Porta Fechada");
    isDoorOpen = false;
    delay(2000);
  }
}

void controlLighting() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  long duration = pulseIn(echoPin, HIGH);
  float distance = duration * 0.034 / 2;

  if (distance < 50 && !isLightOn) { // Se a distância for menor que 50 cm
    digitalWrite(lightLed, HIGH);
    isLightOn = true;
  } else if (distance >= 50 && isLightOn) {
    digitalWrite(lightLed, LOW);
    isLightOn = false;
  }
}

void triggerSOS() {
  lcd.clear();
  lcd.print("SOS CHAMADO!");
  digitalWrite(buzzer, HIGH);
  delay(1000);
  digitalWrite(buzzer, LOW);
  delay(1000);
  lcd.clear();
}

void checkEmergencyButtons() {
  if (digitalRead(emergencyButton1) == LOW) {
    lcd.clear();
    lcd.print("Emergencia Q1!");
    digitalWrite(emergencyLed, HIGH);
    digitalWrite(buzzer, HIGH);
    delay(2000);
    digitalWrite(emergencyLed, LOW);
    digitalWrite(buzzer, LOW);
    lcd.clear();
  }

  if (digitalRead(emergencyButton2) == LOW) {
    lcd.clear();
    lcd.print("Emergencia Q2!");
    digitalWrite(emergencyLed, HIGH);
    digitalWrite(buzzer, HIGH);
    delay(2000);
    digitalWrite(emergencyLed, LOW);
    digitalWrite(buzzer, LOW);
    lcd.clear();
  }
}

void displayMessages() {
  static unsigned long lastMessageTime = 0;
  static int messageIndex = 0;

  const char* messages[] = {
    "Cafe da Manha",
    "Almoco",
    "Recreacao"
  };

  // Verifica se é hora de alternar a mensagem (a cada 5 segundos)
  if (millis() - lastMessageTime > 2500) {
    lcd.clear();

    // Exibe a mensagem ou a temperatura com base no índice
    if (messageIndex % 2 == 0) { // Índices pares: mensagens de refeição
      lcd.print(messages[messageIndex / 2]); // Mapeia índices pares para mensagens
    } else { // Índices ímpares: temperatura
      lcd.print("Temp: ");
      lcd.print(temperature);
      lcd.print(" C");
    }

    // Incrementa o índice de mensagens (loop entre 0 e 5)
    messageIndex = (messageIndex + 1) % 6; // 3 mensagens + 3 temperaturas

    // Atualiza o tempo da última mensagem
    lastMessageTime = millis();
  }
}
```

## Como funciona

A cada volta do `loop()`, o programa executa as funções nesta ordem:

| Função | O que faz |
|---|---|
| `readTemperature()` | Lê o TMP36 e converte para °C. |
| `controlAutomaticDoor()` | Mede a distância. Abaixo de **20 cm** mostra "Porta Aberta" no LCD; ao se afastar, "Porta Fechada". Cada mudança pausa 2 s. |
| `controlLighting()` | Mede a distância de novo. Abaixo de **50 cm** acende o LED D1; ao se afastar, apaga. |
| `triggerSOS()` | Se o botão SOS estiver apertado: mostra "SOS CHAMADO!" e apita por 1 s. |
| `checkEmergencyButtons()` | Se Q1 ou Q2 estiver apertado: mostra "Emergencia Q1!" ou "Emergencia Q2!", acende o LED D2 e apita por 2 s. |
| `displayMessages()` | A cada 2,5 s alterna o texto do LCD: Café da manhã, temperatura, Almoço, temperatura, Recreação, temperatura. |

## Pontos de atenção no código

- **Temperatura 50 °C acima do real.** O TMP36 tem uma tensão de 0,5 V a 0 °C e varia 10 mV por °C. A conta correta é `(tensão - 0,5) * 100`. O código usa `tensão * 100`, então, por exemplo, 25 °C aparece como 75 °C. Para corrigir, troque a linha em `readTemperature()` por:

  ```cpp
  temperature = ((sensorValue * 5.0 / 1024) - 0.5) * 100;
  ```

- **A porta é só uma mensagem.** Não há motor nem servo no circuito: "Porta Aberta" e "Porta Fechada" são apenas textos no LCD.
- **Um sensor para duas funções.** A porta (20 cm) e a iluminação (50 cm) usam o mesmo sensor ultrassônico, medido duas vezes por volta do `loop()`.
- **Pausas bloqueiam o sistema.** Os `delay()` de 1 a 2 s (porta, SOS e emergências) param todo o resto enquanto rodam. Durante uma emergência, por exemplo, o sensor não é lido.
- **Comentário desatualizado.** No `displayMessages()`, o comentário fala em 5 segundos, mas o código usa `2500` (2,5 s).
- **Pull-up repetido.** Os botões têm resistor de 1 kΩ para o 5V no circuito e também `INPUT_PULLUP` no código. Funciona, mas só um dos dois seria necessário.

## Como rodar

1. Monte o circuito no Tinkercad (ou abra o projeto).
2. Cole o código no editor (a biblioteca `LiquidCrystal` já vem incluída) e clique em **Iniciar simulação**.
3. Aproxime um objeto do sensor ultrassônico, aperte os botões SOS e de emergência, e acompanhe as mensagens no LCD.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `Código em C++.txt` | Código do Arduino |
| `Visão Esquemática.pdf` | Esquemático elétrico (Tinkercad) |
| `Lista de Componentes.csv` | Lista de materiais |
| `Visao_Geral.png` | Circuito com as funções anotadas |
