# Montagem de um Servo Motor com ESP32

## Etapa 1: Posicione a ESP32 na Protoboard


## Etapa 2: Verifique a ligação dos fios no Servo Motor

**Identificação dos cabos:**
- **Preto →** GND (terra)  
- **Vermelho →** V+ (alimentação – 5V)  
- **Amarelo →** Sinal Digital  

---

## Etapa 3: Conecte os fios entre o motor e a protoboard

## Etapa 4: Desenvolva o código para controlar o motor


**Explicação:**
- O programa faz o servo, conectado ao **pino digital**, se mover em incrementos de **90° a cada 1 segundo**.  
- Como o servo possui limite de **180°**, ao atingir esse ponto ele retorna, repetindo o ciclo configurado no `loop()`.  
- É utilizada a biblioteca **ESP32Servo**.  
- Para que a ESP32 seja reconhecida pelo Arduino IDE, pode ser necessário instalar o **driver CP210**.  

---

## Etapa 5: Transfira o código para a ESP32 utilizando o Arduino IDE

**Detalhes:**
- A transferência é feita por meio de um **cabo micro-USB**.  

---

## 🔹 Observação Final

Dependendo do modelo da ESP32, pode ser necessário pressionar o botão **BOOT** durante a gravação do código na placa.
