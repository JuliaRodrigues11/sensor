
# Utilizando o Sensor DHT22 com ESP32

## 1. Montagem do Circuito

Coloque a **placa ESP32** na **protoboard**:

Depois, conecte os cabos nos seguintes pontos:

* **Fio preto** → **GND**
* **Fio vermelho** → **5V/VIN**
---

## 2. Código de Funcionamento 🧑‍💻

Escreva o código abaixo para que o **DHT22** funcione corretamente:


### Como o Código Funciona:

* Primeiro, inclua a biblioteca com `#include`
* Defina o **pino digital** utilizado pelo sensor
* No `setup()`, inicialize a comunicação serial e o sensor com `dht.begin();`
* No `loop()`:

  * Os valores de temperatura (`tempDeg`) e umidade (`hum`) são lidos
  * As informações são exibidas no **monitor serial**

---

## 3. Conexão com o Computador

O cabo usado foi do tipo **Micro USB**.

---

## 4. Enviando o Código para o ESP32

Na **IDE Arduino**, clique no botão de **upload (seta para a direita no canto superior esquerdo)** para gravar o programa na placa.

---

## 5. Se aparecer o erro "BOOT"

Em alguns modelos, pode ser preciso:

1. Pressionar o botão **BOOT** durante o envio do código
2. Soltar o botão logo após o início da gravação

---

## 6. Finalização 🎉

Seguindo todos os passos, seu projeto deve estar funcionando sem problemas! 😁👍



