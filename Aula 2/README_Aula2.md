# Aula 2 – LED piscando com Arduino Uno

Um LED vermelho que pisca sozinho: fica **aceso por 1 segundo** e **apagado por 1,5 segundo**, em repetição. Montado e simulado no Tinkercad Circuits.

## O que você precisa

| Ref. | Qtd. | Componente |
|---|---|---|
| U1 | 1 | Arduino Uno R3 |
| – | 1 | Breadboard pequena |
| R1 | 1 | Resistor de 1 kΩ |
| D1 | 1 | LED vermelho |

## Como ligar

1. **Pino 4** do Arduino → resistor R1 (1 kΩ).
2. Resistor R1 → perna longa (anodo) do LED.
3. Perna curta (catodo) do LED → **GND** do Arduino (via trilho negativo da breadboard).

O resistor protege o LED contra excesso de corrente. Não ligue o LED direto no pino sem ele.

## Código

```cpp
void setup() {
  pinMode(4, OUTPUT);
  pinMode(7, OUTPUT);
}

void loop() {
  digitalWrite(4, 1);
  delay(1000);
  digitalWrite(4, 0);
  delay(1500);
}
```

- `digitalWrite(4, 1)` acende o LED e `digitalWrite(4, 0)` apaga.
- `delay(1000)` e `delay(1500)` definem o tempo aceso e apagado, em milissegundos. Mude esses valores para alterar o ritmo.
- O pino 7 é configurado como saída, mas **não é usado** no circuito nem no `loop`. Pode ser removido sem afetar nada.

## Como rodar

1. Monte o circuito (ou abra o projeto no Tinkercad).
2. Cole o código no editor e clique em **Iniciar simulação**.
3. O LED deve piscar no ritmo descrito acima.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `Código em C.txt` | Código do Arduino |
| `Visão.pdf` | Esquemático elétrico (Tinkercad) |
| `Lista_de_Componentes.csv` | Lista de materiais |
| `Funcionamento.png` | Captura da montagem na breadboard |
