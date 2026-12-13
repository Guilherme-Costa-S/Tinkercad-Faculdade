# Aula 6 – Semáforo com pedestres, sensor de presença e poste de luz (Arduino Uno)

Um cruzamento completo no Tinkercad: **semáforo de carros** (verde, amarelo e vermelho), **semáforo de pedestres** (vermelho e verde), **buzzer** que apita durante a travessia, **botão e sensor PIR** de presença e uma **lâmpada** que acende sozinha quando escurece (sensor de luz).

## O que você precisa

| Ref. | Qtd. | Componente |
|---|---|---|
| U1 | 1 | Arduino Uno R3 |
| – | 1 | Breadboard pequena |
| D1, D3 | 2 | LED vermelho |
| D4 | 1 | LED amarelo |
| D2, D6 | 2 | LED verde |
| R2 a R6 | 5 | Resistor de 300 Ω (um para cada LED) |
| S1 | 1 | Botão (pushbutton) |
| R9 | 1 | Resistor de 10 kΩ (pull-down do botão) |
| PIEZO1 | 1 | Piezo (buzzer) |
| PIR1 | 1 | Sensor de presença PIR |
| R10 | 1 | Fotoresistor (LDR) |
| R13 | 1 | Resistor de 1000 kΩ (par do fotoresistor) |
| L1 | 1 | Lâmpada |

## Mapeamento de pinos

| Pino | Ligado a | Função |
|---|---|---|
| **2** | LED verde (D2) | Semáforo de carros: verde |
| **3** | LED amarelo (D4) | Semáforo de carros: amarelo |
| **4** | LED vermelho (D1) | Semáforo de carros: vermelho |
| **5** | LED vermelho (D3) | Pedestres: vermelho (fechado) |
| **6** | LED verde (D6) | Pedestres: verde (travessia liberada) |
| **7** | Botão S1 | Entrada: pedido de travessia |
| **8** | Saída (OUT) do PIR | Entrada: presença detectada |
| **9** | Piezo | Saída: beep durante a travessia |
| **10** | Lâmpada L1 | Saída: poste de luz |
| **A0** | Fotoresistor R10 | Entrada analógica: luminosidade |

### Detalhes da ligação

- **LEDs:** pino → resistor de 300 Ω → LED → GND.
- **Botão:** um lado no 5V e o outro no pino 7, com o resistor de 10 kΩ para o GND (pull-down). Sem apertar, o pino lê `LOW`; apertando, lê `HIGH`.
- **PIR:** VCC no 5V, GND no GND, OUT no pino 8.
- **Fotoresistor:** forma um divisor de tensão com o resistor de 1000 kΩ (5V → fotoresistor → A0 → resistor de 1000 kΩ → GND). Quanto menos luz, menor a leitura.

## Código

```cpp
void setup()
{
  pinMode(2, OUTPUT); // LED CARROS
  pinMode(3, OUTPUT); // LED CARROS
  pinMode(4, OUTPUT); // LED CARROS
  pinMode(5, OUTPUT); // LED PEDESTRE
  pinMode(6, OUTPUT); // LED PEDESTRE
  pinMode(7, INPUT);  // BOTÃO
  pinMode(9, OUTPUT); // PIEZO
  pinMode(8, INPUT);  // PIR
  pinMode(10, OUTPUT); // LÂMPADA

  digitalWrite(4, LOW);  // apagar o vermelho dos carros
  digitalWrite(5, LOW);
  digitalWrite(2, HIGH); // acender o verde dos carros

  digitalWrite(5, HIGH); // pedestres: vermelho aceso
  digitalWrite(6, LOW);  // pedestres: verde apagado

  Serial.begin(115200);
  Serial.println("hello world");
}

void loop()
{
  bool button = digitalRead(7);
  bool presenca = digitalRead(8);

  int luminosidade = analogRead(A0);
  Serial.println(luminosidade);
  if (luminosidade < 511) {
    digitalWrite(10, HIGH);
  } else {
    digitalWrite(10, LOW);
  }

  if ((button) || (presenca))
    digitalWrite(3, HIGH); // acender amarelo
  digitalWrite(2, LOW);    // apagar verde
  delay(3000);

  digitalWrite(4, HIGH);   // carros: vermelho
  digitalWrite(3, LOW);
  digitalWrite(2, LOW);

  digitalWrite(5, LOW);    // pedestres: libera
  digitalWrite(6, HIGH);
  digitalWrite(9, HIGH);   // piezo ligado
  delay(4000);

  digitalWrite(4, LOW);    // carros: verde
  digitalWrite(2, HIGH);

  digitalWrite(5, HIGH);   // pedestres: fecha
  digitalWrite(6, LOW);
  digitalWrite(9, LOW);    // piezo desligado

  delay(6000);
}
```

### Como funciona

**Ciclo do semáforo**

| Etapa | Carros | Pedestres | Piezo | Duração |
|---|---|---|---|---|
| 1 | Amarelo | Vermelho | Desligado | 3 s |
| 2 | Vermelho | Verde | Ligado (apita) | 4 s |
| 3 | Verde | Vermelho | Desligado | 6 s |

**Poste de luz:** a cada volta do `loop()`, `analogRead(A0)` lê a luminosidade (0 a 1023). Se o valor for **menor que 511** (ambiente escuro), a lâmpada do pino 10 acende. Caso contrário, apaga.

O Monitor Serial deve ficar em **115200 baud** e mostra o valor lido do sensor de luz.

## Atenção: o botão e o PIR não controlam o ciclo

No `loop()`, o `if ((button) || (presenca))` está **sem chaves `{ }`**. Com isso, só a primeira linha depois dele (acender o amarelo) depende do botão ou do PIR. O restante do ciclo roda **sempre**, de forma contínua, e o semáforo abre para pedestres mesmo sem ninguém apertar o botão. Sem acionar o botão, o amarelo não acende e, nos 3 s da etapa 1, os carros ficam sem nenhum LED aceso.

Para o ciclo só começar quando alguém apertar o botão ou o PIR detectar presença, coloque o bloco inteiro entre chaves:

```cpp
if ((button) || (presenca))
{
  digitalWrite(3, HIGH);   // amarelo
  digitalWrite(2, LOW);    // apaga verde
  delay(3000);

  digitalWrite(4, HIGH);   // carros: vermelho
  digitalWrite(3, LOW);
  digitalWrite(5, LOW);    // pedestres: verde
  digitalWrite(6, HIGH);
  digitalWrite(9, HIGH);   // piezo ligado
  delay(4000);

  digitalWrite(4, LOW);    // carros: verde
  digitalWrite(2, HIGH);
  digitalWrite(5, HIGH);   // pedestres: vermelho
  digitalWrite(6, LOW);
  digitalWrite(9, LOW);    // piezo desligado
  delay(6000);
}
```

Aqui o `delay` do ciclo também pausa a leitura do sensor de luz, então a lâmpada só atualiza entre os ciclos.

## Como rodar

1. Monte o circuito no Tinkercad (ou abra o projeto).
2. Cole o código no editor e clique em **Iniciar simulação**.
3. Aperte o botão ou mova o objeto na frente do PIR, e altere a luz no fotoresistor para ver a lâmpada acender e apagar.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `Código em C++.txt` | Código do Arduino |
| `Visão Esquemática.pdf` | Esquemático elétrico (Tinkercad) |
| `Tabela de Componentes.csv` | Lista de materiais |
| `Funcionamento.png` | Captura da montagem na breadboard |
