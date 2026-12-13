# Aula 7 – Máquina de Suco com Arduino Uno

Simulação de uma máquina de suco com **3 botões** (laranja, morango e laranja com morango) e **5 LEDs** que representam as etapas da produção: fruta, água, açúcar e misturador. Ao apertar um botão, a máquina executa a receita completa, etapa por etapa. Montado e simulado no Tinkercad Circuits.

## O que você precisa

| Ref. | Qtd. | Componente |
|---|---|---|
| U1 | 1 | Arduino Uno R3 |
| – | 1 | Breadboard pequena |
| S1, S2, S3 | 3 | Botão (pushbutton) |
| D1 | 1 | LED laranja |
| D2 | 1 | LED vermelho |
| D3 | 1 | LED branco |
| D4 | 1 | LED azul |
| D5 | 1 | LED verde |
| R1 a R8 | 8 | Resistor de 1 kΩ |

## Mapeamento de pinos

### Botões (entradas)

| Pino | Botão | Receita |
|---|---|---|
| **13** | Suco de laranja | Laranja |
| **12** | Suco de morango | Morango |
| **11** | Suco misto | Laranja com morango |

Cada botão liga o **5V** ao pino de entrada, com um resistor de 1 kΩ para o **GND** (pull-down). Sem apertar, o pino lê `LOW`; apertando, lê `HIGH`.

### LEDs (saídas)

| Pino | LED | Representa |
|---|---|---|
| **7** | Laranja (D1) | Suco de laranja |
| **6** | Vermelho (D2) | Suco de morango |
| **5** | Branco (D3) | Água |
| **4** | Azul (D4) | Açúcar |
| **3** | Verde (D5) | Misturador |

Cada LED tem o seu resistor de 1 kΩ em série, ligado ao GND.

## Código

```cpp
int laranja = 13;
int morango = 12;
int laranjamorango = 11;
int ledlaranja = 7;
int ledmorango = 6;
int ledagua = 5;
int ledacucar = 4;
int ledmisturador = 3;

void setup()
{
  pinMode(13, INPUT);
  pinMode(12, INPUT);
  pinMode(11, INPUT);
  pinMode(7, OUTPUT);
  pinMode(6, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(4, OUTPUT);
  pinMode(3, OUTPUT);
}

void loop()
{
  // suco de laranja
  if (digitalRead(13) == 1)
  {
    digitalWrite(7, 1);
    delay(3000);
    digitalWrite(7, 0);
    digitalWrite(5, 1);
    delay(3000);
    digitalWrite(5, 0);
    digitalWrite(4, 1);
    delay(2000);
    digitalWrite(4, 0);
    digitalWrite(3, 1);
    delay(4000);
    digitalWrite(3, 0);
    Serial.println("Suco Laranja em produção");
  }

  // suco de morango
  if (digitalRead(12) == 1)
  {
    digitalWrite(6, 1);
    delay(3000);
    digitalWrite(6, 0);
    digitalWrite(5, 1);
    delay(3000);
    digitalWrite(5, 0);
    digitalWrite(4, 1);
    delay(2000);
    digitalWrite(4, 0);
    digitalWrite(3, 1);
    delay(4000);
    digitalWrite(3, 0);
    Serial.println("Suco Morango em produção");
  }

  // suco de laranja com morango
  if (digitalRead(11) == 1)
  {
    digitalWrite(7, 1);
    digitalWrite(6, 1);
    delay(3000);
    digitalWrite(6, 0);
    digitalWrite(7, 0);
    digitalWrite(5, 1);
    delay(3000);
    digitalWrite(5, 0);
    digitalWrite(4, 1);
    delay(2000);
    digitalWrite(4, 0);
    digitalWrite(3, 1);
    delay(4000);
    digitalWrite(3, 0);
    Serial.println("Suco Laranja com Morango em produção");
  }
}
```

### Como funciona

O `loop()` verifica os três botões. Quando um deles está pressionado, a máquina executa a receita correspondente, uma etapa de cada vez:

| Etapa | LED aceso | Duração |
|---|---|---|
| 1 – Fruta | Laranja (7), vermelho (6) ou os dois juntos, conforme a receita | 3 s |
| 2 – Água | Branco (5) | 3 s |
| 3 – Açúcar | Azul (4) | 2 s |
| 4 – Misturador | Verde (3) | 4 s |

Cada receita dura **12 segundos**. A diferença entre elas é só a etapa 1:

- **Laranja:** só o LED laranja.
- **Morango:** só o LED vermelho.
- **Laranja com morango:** os dois LEDs juntos.

### Observações

- **Botão durante a produção:** como a receita usa `delay()`, a máquina não lê os botões enquanto produz. Um aperto nesse intervalo é ignorado.
- **Monitor Serial:** o código usa `Serial.println()`, mas **não chama `Serial.begin()`** no `setup()`. Por isso as mensagens ("Suco Laranja em produção" etc.) não aparecem. Para vê-las, adicione `Serial.begin(9600);` no `setup()`.
- **Variáveis sem uso:** os nomes `laranja`, `morango`, `ledlaranja` e os outros estão declarados, mas o código usa os números dos pinos diretamente. Funciona, mas dá para trocar os números pelos nomes para ficar mais legível.

## Como rodar

1. Monte o circuito no Tinkercad (ou abra o projeto).
2. Cole o código no editor e clique em **Iniciar simulação**.
3. Aperte um dos três botões e acompanhe os LEDs acendendo em sequência.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `Código em C++.txt` | Código do Arduino |
| `Visão Esquemática.pdf` | Esquemático elétrico (Tinkercad) |
| `Funcionamento.csv` | Lista de materiais |
| `Funcionamento.png` | Captura da montagem na breadboard |
