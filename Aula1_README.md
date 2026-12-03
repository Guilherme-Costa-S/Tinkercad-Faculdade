# Aula 1 – Botões e LED com Arduino Uno (Tinkercad)

Circuito simples de **entradas digitais** (2 botões com resistor de pull-down) e **saída digital** (1 LED vermelho com resistor limitador), montado e simulado no [Tinkercad Circuits](https://www.tinkercad.com/circuits).

> Esquemático gerado em 03/12/2026 (folha 1/1, título "Aula 1").

---

## Componentes

| Referência | Qtd. | Componente |
|---|---|---|
| U1 | 1 | Arduino Uno R3 |
| – | 1 | Breadboard pequena |
| R1, R2, R3 | 3 | Resistor 1 kΩ |
| D1 | 1 | LED vermelho |
| S1, S2 | 2 | Botão (pushbutton) |

---

## Mapeamento de pinos

| Pino Arduino | Conectado a | Função |
|---|---|---|
| **D3** | Botão **S2** (+ resistor R2 para GND) | Entrada digital |
| **D7** | Botão **S1** (+ resistor R1 para GND) | Entrada digital |
| **D10** | Resistor R3 → LED D1 → GND | Saída digital |
| **5V** | Outro terminal de S1 e S2 | Alimentação dos botões |
| **GND** | R1, R2 e catodo do LED | Referência (terra) |

### Ligação de cada parte

- **Botões (S1 e S2):** um terminal vai ao **5V**; o outro terminal vai ao pino de entrada (D7 e D3, respectivamente) e, ao mesmo tempo, a um resistor de 1 kΩ (R1 e R2) para o **GND**. Os resistores funcionam como **pull-down**: a entrada lê `LOW` com o botão solto e `HIGH` com o botão pressionado.
- **LED (D1):** pino **D10** → resistor **R3 (1 kΩ)** → anodo do LED; catodo do LED → **GND**. O resistor limita a corrente do LED.

---

## Arquivos do projeto

| Arquivo | Descrição |
|---|---|
| `Aula_1_Visão_Esquemática.pdf` | Esquemático elétrico exportado do Tinkercad |
| `Aula_1_Tabela_de_Componentes.csv` | Lista de materiais (BOM) |
| `Captura_de_tela_2026-12-03_001300.png` | Captura da montagem na breadboard (visão do Tinkercad) |
| `Aula_7_project._u` | Arquivo temporário/de bloqueio do CODESYS (aberto durante a edição do projeto `Aula7`); **não contém lógica de programa** e pode ser ignorado ou apagado |

---

## Como reproduzir

1. Abra o Tinkercad Circuits e crie um novo circuito.
2. Adicione os componentes da tabela acima.
3. Ligue o **5V** e o **GND** do Arduino aos trilhos (+ e −) da breadboard.
4. Monte os botões S1 e S2 com seus resistores de pull-down (R1 e R2) e ligue-os a **D7** e **D3**.
5. Monte o LED com o resistor R3 e ligue ao pino **D10**.
6. Confira com o esquemático em PDF.

---

## Exemplo de código (sugestão)

Os arquivos enviados não incluem o sketch. Abaixo, um exemplo básico compatível com a montagem (S1 liga o LED, S2 desliga):

```cpp
const int BOTAO_S1 = 7;
const int BOTAO_S2 = 3;
const int LED_D1   = 10;

void setup() {
  pinMode(BOTAO_S1, INPUT);   // pull-down externo (R1)
  pinMode(BOTAO_S2, INPUT);   // pull-down externo (R2)
  pinMode(LED_D1, OUTPUT);
}

void loop() {
  if (digitalRead(BOTAO_S1) == HIGH) digitalWrite(LED_D1, HIGH);
  if (digitalRead(BOTAO_S2) == HIGH) digitalWrite(LED_D1, LOW);
}
```

---

## Observações

- O mapeamento de pinos foi extraído do esquemático em PDF e conferido com a captura da breadboard.
- O papel exato dos botões (qual liga/desliga o LED) não está definido nos arquivos; ajuste o código conforme a atividade da aula.
