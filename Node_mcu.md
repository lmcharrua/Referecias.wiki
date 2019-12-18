# Node MCU

## Instalação: 

### Driver da placa

Fazer download do driver do conversor USB da placa em: http://www.wch.cn/download/CH341SER_ZIP.html.

Instalar o driver.

### Arduino IDE

Fazer o download e isntalação do Arduino IDE de http://www.arduino.cc.

Abrir o menu Ficheiro->Preferências e colocar http://arduino.esp8266.com/stable/package_esp8266com_index.json no campo "URL Adicionais do Gestor de Placas:".

No menu Ferramentas->Placas:xxx->Gestor de placas

Seleccionar ou escrever no campo de busca "esp8266 by ESP8266 Community".

Voltar ao menu Ferramentas->Placas:xxx e seleccionar "NodeMCU 1.0 (ESP12E Module)", novamente no menu Ferramentas-> garantir que CPU Frequency = 80MHz, Memory size = 4M (3M SPIFFS e baud rate de 115200.

Começar a criar código, ou experimentar com exemplos incluídos....

https://nodemcu.readthedocs.io/en/master/

