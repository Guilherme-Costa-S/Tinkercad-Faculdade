# Aula 3 – Semáforo Simples com Arduino Uno

Três LEDs (vermelho, amarelo e verde) que acendem um de cada vez, em sequência e em repetição, simulando um semáforo. Montado e simulado no Tinkercad Circuits.

## O que você precisa

| Ref. | Qtd. | Componente |
|---|---|---|
| U1 | 1 | Arduino Uno R3 |
| – | 1 | Breadboard pequena |
| R1, R2, R3 | 3 | Resistor de 1 kΩ |
| D1 | 1 | LED vermelho |
| D2 | 1 | LED amarelo |
| D3 | 1 | LED verde |

## Como ligar

Cada LED tem o seu próprio resistor e o seu próprio pino. Todos compartilham o mesmo GND.

| LED | Pino do Arduino |
|---|---|
| D1 – Vermelho | **13** |
| D2 – Amarelo | **12** |
| D3 – Verde | **11** |

Em cada LED: pino do Arduino → LED (perna longa, anodo) → resistor de 1 kΩ → **GND** (trilho negativo da breadboard, ligado ao GND do Arduino). Os resistores protegem os LEDs contra excesso de corrente.

## Código

```cpp
int led1 = 13;  // vermelho
int led2 = 12;  // amarelo
int led3 = 11;  // verde

void setup() {
  pinMode(led1, OUTPUT);
  pinMode(led2, OUTPUT);
  pinMode(led3, OUTPUT);
}

void loop() {
  digitalWrite(led1, HIGH);
  delay(10000);
  digitalWrite(led1, 0);

  digitalWrite(led2, 1);
  delay(10000);
  digitalWrite(led2, 0);

  digitalWrite(led3, 1);
  delay(1000);
  digitalWrite(led3, 0);
}
```

### Como funciona

A sequência se repete sem parar:

| Etapa | LED aceso | Tempo |
|---|---|---|
| 1 | Vermelho (pino 13) | 10 segundos |
| 2 | Amarelo (pino 12) | 10 segundos |
| 3 | Verde (pino 11) | 1 segundo |

`digitalWrite(pino, HIGH)` (ou `1`) acende o LED e `digitalWrite(pino, LOW)` (ou `0`) apaga. `delay()` recebe o tempo em milissegundos.

### Atenção aos tempos

Os comentários do código original dizem "1000 millisecond(s)", mas os valores reais são `10000` (10 s) para o vermelho e o amarelo. Se a ideia era um semáforo mais realista, ajuste os `delay()`, por exemplo:

- vermelho: `5000` (5 s)
- verde: `5000` (5 s)
- amarelo: `2000` (2 s)

Na ordem atual (vermelho → amarelo → verde), o amarelo vem antes do verde. Num semáforo real a ordem é verde → amarelo → vermelho. Troque a ordem dos blocos no `loop()` se quiser essa sequência.

## Como rodar

1. Monte o circuito no Tinkercad (ou abra o projeto).
2. Cole o código no editor e clique em **Iniciar simulação**.
3. Os LEDs devem acender em sequência, conforme a tabela acima.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `Código em C++.txt` | Código do Arduino |
| `Visão Esquemática.pdf` | Esquemático elétrico (Tinkercad) |
| `Lista de Componentes.csv` | Lista de materiais |
| `Funcionamento.png` | Captura da montagem na breadboard |
