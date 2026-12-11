# Aula 4 – Potenciômetro com Arduino Uno

Leitura de um **potenciômetro** na entrada analógica A0, conversão do valor para uma escala de 0 a 100 e controle de uma saída digital (pino 10) conforme esse valor. A ideia é simular um sensor de temperatura que liga ou desliga uma válvula. Montado e simulado no Tinkercad Circuits.

## O que você precisa

| Ref. | Qtd. | Componente |
|---|---|---|
| U1 | 1 | Arduino Uno R3 |
| – | 1 | Breadboard pequena |
| Rpot1 | 1 | Potenciômetro de 250 kΩ |
| Meter1 | 1 | Multímetro (voltagem) |

## Como ligar

| Terminal do potenciômetro | Ligado a |
|---|---|
| Um extremo | **5V** do Arduino |
| Outro extremo | **GND** do Arduino |
| Central (cursor) | **A0** (entrada analógica) |

O multímetro serve só para ver a tensão do cursor (na captura marca 4,60 V). Ele aparece na montagem da breadboard, mas não faz parte do esquemático.

## Código

```cpp
float temp;
float maptemp;
int valv = 10;

void setup() {
  Serial.begin(9600);
  pinMode(valv, OUTPUT);
}

void loop() {
  temp = analogRead(A0);
  maptemp = map(temp, 0, 1023, 0, 100);
  if (maptemp > 80) {
    digitalWrite(10, 0);
  } else {
    digitalWrite(10, 1);
  }
  Serial.println(temp);
  Serial.println(maptemp);
  delay(200);
}
```

### Como funciona

1. `analogRead(A0)` lê a tensão do cursor e devolve um número de **0 a 1023** (0 V a 5 V).
2. `map(temp, 0, 1023, 0, 100)` converte esse número para uma escala de **0 a 100**, como se fosse uma temperatura em °C.
3. Se o valor convertido for **maior que 80**, o pino 10 vai a `0` (desligado). Caso contrário, vai a `1` (ligado).
4. O valor bruto e o valor convertido são enviados ao **Monitor Serial** (9600 baud), um por linha, a cada 200 ms.

| Posição do potenciômetro | Tensão aproximada | Pino 10 |
|---|---|---|
| Até cerca de 80% | até ~4 V | Ligado (`1`) |
| Acima de 80% | acima de ~4 V | Desligado (`0`) |

Na captura (4,60 V), o valor lido é cerca de 940 e o convertido cerca de 91. Por isso o pino 10 fica desligado.

### Observação

O pino 10 está configurado como saída para a "válvula", mas **nenhum componente está ligado a ele** no circuito. Para ver o efeito, conecte um LED com resistor (por exemplo, 1 kΩ) ao pino 10 e ao GND. Sem isso, só dá para acompanhar o resultado pelo Monitor Serial.

## Como rodar

1. Monte o circuito no Tinkercad (ou abra o projeto).
2. Cole o código no editor e clique em **Iniciar simulação**.
3. Abra o **Monitor Serial** (botão abaixo do editor) e gire o potenciômetro para ver os valores mudarem.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `Código.txt` | Código do Arduino |
| `Visão Esquemática.pdf` | Esquemático elétrico (Tinkercad) |
| `Lista de componentes.csv` | Lista de materiais |
| `Funcionamento.png` | Captura da montagem na breadboard |
