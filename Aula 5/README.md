# Aula 5 – Estacionamento com sensores de luz (Arduino Uno)

Simulação de um estacionamento com **3 vagas**. Cada vaga tem um sensor de luz (fotoresistor) e dois LEDs: **vermelho** e **verde**. Quando o sensor fica no escuro (por exemplo, coberto por um carro), o LED vermelho acende. Quando recebe luz, acende o verde. Montado e simulado no Tinkercad Circuits.

## O que você precisa

| Ref. | Qtd. | Componente |
|---|---|---|
| U1 | 1 | Arduino Uno R3 |
| – | 1 | Breadboard pequena |
| R1, R2, R4 | 3 | Fotoresistor (LDR) |
| R3, R5, R6 | 3 | Resistor de 1 kΩ (par de cada fotoresistor) |
| R7 a R12 | 6 | Resistor de 1 kΩ (um para cada LED) |
| D1, D2, D3 | 3 | LED vermelho |
| D4, D5, D6 | 3 | LED verde |

## Como ligar

### Sensores de luz

Cada fotoresistor forma um divisor de tensão com um resistor de 1 kΩ: **5V → resistor 1 kΩ → ponto de leitura → fotoresistor → GND**. O ponto de leitura vai para uma entrada analógica.

| Vaga | Entrada analógica |
|---|---|
| 1 | **A1** |
| 2 | **A2** |
| 3 | **A3** |

### LEDs

Cada LED tem o seu resistor de 1 kΩ em série, ligado ao GND.

| Vaga | LED vermelho | LED verde |
|---|---|---|
| 1 | pino **13** (D3) | pino **12** (D6) |
| 2 | pino **11** (D2) | pino **10** (D5) |
| 3 | pino **9** (D1) | pino **8** (D4) |

Os trilhos da breadboard levam o **5V** e o **GND** do Arduino para todos os componentes.

## Código

```cpp
int lv1 = 13;   // vaga 1 - vermelho
int lvv1 = 12;  // vaga 1 - verde
int lv2 = 11;   // vaga 2 - vermelho
int lvv2 = 10;  // vaga 2 - verde
int lv3 = 9;    // vaga 3 - vermelho
int lvv3 = 8;   // vaga 3 - verde

int s1;
int s2;
int s3;

void setup() {
  pinMode(lv1, OUTPUT);
  pinMode(lvv1, OUTPUT);
  pinMode(lv2, OUTPUT);
  pinMode(lvv2, OUTPUT);
  pinMode(lv3, OUTPUT);
  pinMode(lvv3, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  s1 = analogRead(A1);
  s2 = analogRead(A2);
  s3 = analogRead(A3);

  if (s1 > 628) {
    digitalWrite(lv1, 1);
    digitalWrite(lvv1, 0);
  } else {
    digitalWrite(lv1, 0);
    digitalWrite(lvv1, 1);
  }

  if (s2 > 628) {
    digitalWrite(lv2, 1);
    digitalWrite(lvv2, 0);
  } else {
    digitalWrite(lv2, 0);
    digitalWrite(lvv2, 1);
  }

  if (s3 > 628) {
    digitalWrite(lv3, 1);
    digitalWrite(lvv3, 0);
  } else {
    digitalWrite(lv3, 0);
    digitalWrite(lvv3, 1);
  }
}
```

### Como funciona

1. `analogRead()` lê cada sensor e devolve um valor de **0 a 1023** (0 V a 5 V).
2. Como o fotoresistor está ligado ao GND, **menos luz = mais resistência = leitura mais alta**.
3. Se a leitura passar de **628** (cerca de 3,1 V), o sensor está no escuro: acende o **vermelho** e apaga o verde (vaga ocupada).
4. Caso contrário, acende o **verde** e apaga o vermelho (vaga livre).
5. Cada uma das 3 vagas funciona de forma independente.

Para ajustar a sensibilidade, mude o valor `628` nos três `if`.

### Atenção ao arquivo de código

O arquivo `Código em C++.txt` termina com uma letra **`c`** solta depois da última chave `}`. Isso causa erro ao compilar. Apague esse `c` antes de rodar. O código acima já está sem ele.

Também há um `Serial.begin(9600)` no `setup()`, mas o programa não imprime nada no Monitor Serial.

## Como rodar

1. Monte o circuito no Tinkercad (ou abra o projeto).
2. Cole o código no editor e clique em **Iniciar simulação**.
3. Clique em cada fotoresistor e ajuste a luz: com pouca luz acende o vermelho, com muita luz acende o verde.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `Código em C++.txt` | Código do Arduino |
| `Visão Esquemática.pdf` | Esquemático elétrico (Tinkercad) |
| `Tabela Esquemática.csv` | Lista de materiais |
| `Funcionamento.png` | Captura da montagem na breadboard |
