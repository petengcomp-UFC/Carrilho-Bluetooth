# Carrinho Bluetooth com ESP32

Este projeto consiste em um carrinho controlado via Bluetooth utilizando um ESP32, uma ponte H para controle dos motores e dois LEDs auxiliares. O controle é feito por meio de comandos enviados por um aplicativo Bluetooth no celular.

## Objetivo

Controlar um carrinho remotamente por Bluetooth, permitindo os seguintes movimentos:

- Andar para frente
- Andar para trás
- Virar para a esquerda
- Virar para a direita
- Parar
- Ligar e desligar LEDs auxiliares

## Componentes utilizados

- ESP32
- Ponte H, como L298N ou similar
- 2 motores DC
- 2 LEDs
- Resistores para os LEDs
- Fonte/bateria para alimentação dos motores
- Aplicativo Bluetooth Serial no celular
- Jumpers

## Funcionamento geral

O ESP32 utiliza a biblioteca `BluetoothSerial.h` para criar uma comunicação Bluetooth clássica com o celular. Após o pareamento com o dispositivo chamado **Carrinho Bluetooth**, o aplicativo envia caracteres para o ESP32.

Cada caractere recebido representa uma ação diferente. O ESP32 interpreta esse comando e aciona os pinos conectados à ponte H, controlando o sentido de rotação dos motores.

## Tabela de pinos

| Função | Pino no ESP32 | Descrição |
|---|---:|---|
| IN1 | GPIO 12 | Entrada 1 da ponte H |
| IN2 | GPIO 14 | Entrada 2 da ponte H |
| IN3 | GPIO 27 | Entrada 3 da ponte H |
| IN4 | GPIO 26 | Entrada 4 da ponte H |
| LED 1 | GPIO 34 | LED auxiliar 1 |
| LED 2 | GPIO 35 | LED auxiliar 2 |

> Atenção: no ESP32, os pinos GPIO 34 e GPIO 35 são somente entrada. Portanto, eles não devem ser usados como saída para LEDs. Recomenda-se trocar para pinos como GPIO 32 e GPIO 33.

## Tabela de pinos recomendada

| Função | Pino recomendado no ESP32 | Descrição |
|---|---:|---|
| IN1 | GPIO 12 | Entrada 1 da ponte H |
| IN2 | GPIO 14 | Entrada 2 da ponte H |
| IN3 | GPIO 27 | Entrada 3 da ponte H |
| IN4 | GPIO 26 | Entrada 4 da ponte H |
| LED 1 | GPIO 32 | LED auxiliar 1 |
| LED 2 | GPIO 33 | LED auxiliar 2 |

## Comandos Bluetooth

| Comando | Ação |
|---|---|
| `F` | Move o carrinho para frente |
| `B` | Move o carrinho para trás |
| `L` | Vira o carrinho para a esquerda |
| `R` | Vira o carrinho para a direita |
| `S` | Para o carrinho |
| `W` | Liga os LEDs |
| `w` | Desliga os LEDs |

## Lógica dos movimentos

### Frente

```cpp
digitalWrite(IN1, LOW);
digitalWrite(IN2, HIGH);
digitalWrite(IN3, LOW);
digitalWrite(IN4, HIGH);
