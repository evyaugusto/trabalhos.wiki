Objetivo desta wiki é divulgar os passos necessários para a construção de uma série de dispositivos eletrônicos utilizados em uma sequência didática para abordar aspectos da Física Quântica presentes no nosso dia a dia.

## `O LED piscante`
![image](https://github.com/evyaugusto/trabalhos/assets/91223573/f4d581b5-d161-483d-8e28-d5bbbd90d464)

Para montagem devem ser seguidos os seguintes passos:
1. Coloque o Arduino NANO no centro, próximo a um dos extremos da protoboard MB102.
2. No outro extremo do MB102 coloque a fonte de energia respeitando a polaridade: positivo no trilho vermelho e negativo na trilha azul.
3. Distribua o LED branco, o botão e a tela LCD no espaço restante, conforme mostrado na figura acima.
4. A partir do pino D7 do Arduino, conecte um resistor de 330 Ω em série ao terminal positivo (a perna mais longa) do LED branco transparente. O outro extremo do LED deve ser ligado ao trilho azul da protoboard.
5. Coloque o botão no meio do protoboard (ver figura 1). A configuração adoptada para a ligação com o Arduino é a chamada “Pull-down”: Um dos lados do botão é conectado à fonte de energia, ou seja, a um terminal ao trilho vermelho, e o outro terminal é conectado ao trilho azul através de um resistor de 10 kΩ. Um dois outros dois terminais (aquele oposto à terminal em série com resistência) é ligado diretamente ao pino D6 do Arduino.
6. Conecte o terminal central do potenciômetro de 1 kΩ ao pino A0 do Arduino. Os outros terminais devem ser ligados aos trilhos azul e vermelho para fornecer energia.
7. O terminal GND da telinha LCD deve ser ligado à trilha vermelha do protoboard e o terminal VCC à trilha azul. Os terminais SDA e SCL devem ser ligados aos pinos A4 e A5 do Arduino, respectivamente.

### Programação do Arduino

```
#include#include
#include<Wire.h>
<Adafruit_GFX.h>
<Adafruit_SSD1306.h>

Adafruit_SSD1306 display = Adafruit_SSD1306();
void calibra();
//SDA --> A4
//SCL --> A5
int volPWM = 0;
int valor_pot = 0;
int pinLed = 7;
int pinoBot = 6;
unsigned long t1, t2, ttemp;
bool estado = false;
bool teste = false;
int sitBotao = 0;
unsigned long t1Local, Dc1p, Dc1m, T1;
unsigned long contaP1, contaM1;
void setup() {
  Wire.begin();
  display.begin(SSD1306_SWITCHCAPVCC, 0x3C);
  display.setTextColor(WHITE);
  display.setTextSize(1);
  display.setRotation(2);
  display.clearDisplay();
  Serial.begin(57600);
  pinMode(pinLed, OUTPUT);
  pinMode(pinoBot, INPUT);
  t1 = micros();
}
void loop() {
  t2 = micros();
  valor_pot = analogRead(A0);
  volPWM
    = map(valor_pot, 0, 1023, 1, 32768);
  if (t2 - t1 >= volPWM) {
    t1 = t2;
    digitalWrite(pinLed, estado);
    estado = !estado;
  }
  sitBotao = digitalRead(pinoBot);
  if (sitBotao == HIGH) CalculaFeq();
}
void CalculaFeq() {
  display.clearDisplay();
  display.setCursor(1, 1);
  display.print("Ajustando Periodo ...");
  display.display();
  t1Local = micros();
  do {
    t2 = micros();
    if (t2 - t1 >= volPWM) {
      t1 = t2;
      digitalWrite(pinLed, estado);
      estado = !estado;
    }
  } while (micros() - t1Local < 5000000);
  display.clearDisplay();
  display.setCursor(3, 10);
  display.print("Calc. Periodo ...");
  display.display();
  Dc1p = 0;
  Dc1m = 0;
  contaP1 = 0;
  contaM1 = 0;
  t1Local = t1;
  do {
    t2 = micros();
    if (t2 - t1 >= volPWM) {
      ttemp = t1;
      t1
        = t2;
      digitalWrite(pinLed, estado);
      if (estado == true) {
        Dc1p += t2 - ttemp;
        contaP1 += 1;
      } else {
        Dc1m += t2 - ttemp;
        //Serial.println(t2 - ttemp);
        contaM1 += 1;
      }
      estado = !estado;
    }
  } while (micros() - t1Local < 20000000);
  Dc1p = (float) Dc1p / (float) contaP1;
  Dc1m = (float) Dc1m / (float) contaM1;
  T1 = Dc1p + Dc1m;
  display.clearDisplay();
  display.setCursor(1, 1);
  display.print("Periodo e Duty Cycle:");
  display.setCursor(1, 10);
  display.print("Led: ");
  display.print(T1);
  display.print(" us, ");
  display.print((int)(100.0 * (float) Dc1p / (float) T1));
  display.print(", ");
  display.print((int)(100.0 * (float) Dc1m / (float) T1));
  display.display();
}
```
## O led piscante e os fotossensores
![image](https://github.com/evyaugusto/trabalhos/assets/91223573/424562b3-f487-462b-80e4-60119f9cd7c8)

Para montagem devem ser seguidos os seguintes passos:
1. Monte o dispositivo do LED piscante [da primeira seção](#o-led-piscante).
2. Adicione um segundo LED branco cálido (amarelado) próximo ao LCD. O terminal negativo do LED deve ser ligado à trilha azul energizada do protoboard e o terminal positivo ao pino D3 do Arduino via um resistência de 330 Ω.
3. Adicione o fotossensor:
   1.  No caso do fotodiodo BPW34, conecte o terminal negativo do BPW34 à trilha azul energizada do protoboard e o outro terminal deve ser conectado tanto ao pino A1 do Arduino como  também à trilha vermelha do protoboard, via um resistor de 1 kΩ.
   2.  No caso da fotoresistência ou LDR, a ligação é similar à do fotodiodo BPW34, com a diferença de o LDR não tem polaridade que deva ser respeitada.


