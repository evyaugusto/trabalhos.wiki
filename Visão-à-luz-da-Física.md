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

![image](https://github.com/evyaugusto/trabalhos/assets/91223573/5dc5b527-ba11-4f71-af5f-4a36f716b5ac)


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

### Programação do Arduino
#### Para o caso da foto resistência ou LDR

![image](https://github.com/evyaugusto/trabalhos/assets/91223573/174234b2-8513-4dff-a60b-6ae7a25f4380)

```
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

Adafruit_SSD1306 display = Adafruit_SSD1306();

void calibra();
//SDA --> A4
//SCL --> A5

int volPWM=0;
int valor_pot=0, maxValorLuz;
int pinLed=12;
int pinLed2=11;
int pinoBot=6;
unsigned long t1, t2, ttemp, tLdr, tLdrOld, dt = 60;
bool estado = false, estadoLdr = false, estadoLdrOld = false;
bool teste = false;

int pinoSensorLuz = A1;          	 
int valorLuz = 0;
int sitBotao = 0;

unsigned long t1Local, Dc1p, Dc2p, Dc1m, Dc2m, T1, T2;
unsigned long contaP1, contaM1, contaP2, contaM2;

void setup() {
  Wire.begin();
  display.begin(SSD1306_SWITCHCAPVCC, 0x3C);
  display.setTextColor(WHITE);
  display.setTextSize(1);
  display.setRotation(2);
  display.clearDisplay();
 
  Serial.begin(57600);
  pinMode(pinLed,OUTPUT);
  pinMode(pinLed2,OUTPUT);
  pinMode(pinoBot, INPUT);
  t1 = millis();
  calibra();
}

void calibra(){
  int conta, acumula;
 
  display.clearDisplay();
  display.setCursor(1,1);
  display.print("calibrando ...");
  display.display();
 
  t1Local = t1;
  maxValorLuz = 0;
  acumula 	= 0;
  conta   	= -3;

  do{
   t2 = millis();
   if (t2 - t1 >= 1000){
  	t1 = t2;
  	digitalWrite(pinLed,estado);
  	estado   = !estado;
 	 
  	Serial.println(maxValorLuz);	 
  	conta++;
  	if (conta > 0) acumula += maxValorLuz;
	}
	valorLuz  = analogRead(pinoSensorLuz);
	if (valorLuz > maxValorLuz) maxValorLuz = valorLuz;
  } while (millis() - t1Local < 20000);
 
  maxValorLuz = acumula / conta;
  Serial.print("valor medio = ");
  Serial.println(maxValorLuz);

  display.clearDisplay();
  display.setCursor(1,1);
  display.print("calibracao:");
  display.setCursor(1,10);
  display.print("Max. val escuro = ");
  display.print(maxValorLuz);
 
  maxValorLuz *= 0.7079;  //-3db --> 10^(-3.0/20.)
  Serial.print("-3db = ");
  Serial.println(maxValorLuz);

  display.setCursor(1,20);
  display.print("-3db = ");
  display.print(maxValorLuz);
  display.display();
}

void loop() {
  t2 = millis();
  valor_pot = analogRead(A0);
  volPWM	= map(valor_pot,0,1023,1,512);
  if (t2 - t1 >= volPWM){
	t1 = t2;
	digitalWrite(pinLed,estado);
	estado = !estado;
  }
 
  valorLuz  = analogRead(pinoSensorLuz);
  if(valorLuz>maxValorLuz)
  {           	 
	digitalWrite(pinLed2,LOW);
  }
  else
  {               	 
	digitalWrite(pinLed2,HIGH);
  }
  sitBotao = digitalRead(pinoBot);
  if (sitBotao == HIGH) CalculaFeq();
}

void CalculaFeq(){
 
  display.clearDisplay();
  display.setCursor(1,1);
  display.print("Ajustando Freq ...");
  display.display();

  t1Local = millis();
  do {
	t2 = millis();
	if (t2 - t1 >= volPWM){
  	t1 = t2;
  	digitalWrite(pinLed,estado);
  	estado = !estado;
	}
    
	valorLuz  = analogRead(pinoSensorLuz);
	if(valorLuz>maxValorLuz)  {
  	digitalWrite(pinLed2,LOW);
  	estadoLdr = true;
	} else   {
  	digitalWrite(pinLed2,HIGH);
  	estadoLdr = false;
	}    
  } while (millis() - t1Local < 20000);
 
  tLdr	= millis();
  tLdrOld = tLdr;
  estadoLdrOld = estadoLdr;
 
  display.clearDisplay();
  display.setCursor(3,10);
  display.print("Calc. Freq. ...");
  display.display();
 
  Dc1p = 0;
  Dc2p = 0;
  Dc1m = 0;
  Dc2m = 0;

  contaP1 = 0;
  contaM1 = 0;
  contaP2 = 0;
  contaM2 = 0;

  t1Local = t1;
  do {
	t2 = millis();
	if (t2 - t1 >= volPWM){
  	ttemp = t1;
  	t1	= t2;
  	digitalWrite(pinLed,estado);
  	if (estado == true){
    	Dc1p += t2 - ttemp;
    	contaP1 += 1;
  	} else {
    	Dc1m += t2 - ttemp;
    	contaM1 += 1;
  	}
  	estado = !estado;
	}
    
	valorLuz  = analogRead(pinoSensorLuz);    
    
	if(valorLuz>maxValorLuz)  {
  	digitalWrite(pinLed2,LOW);
  	estadoLdr = false;
	} else   {
  	digitalWrite(pinLed2,HIGH);
  	estadoLdr = true;
	}

	if (estadoLdrOld != estadoLdr){
  	tLdrOld = tLdr;
  	tLdr = millis();
  	if (estadoLdrOld) {
    	Dc2p += tLdr - tLdrOld;
    	contaP2 += 1;
  	} else{
    	Dc2m += tLdr - tLdrOld;
    	contaM2 += 1;
  	}
  	estadoLdrOld = estadoLdr;
	}
    
  } while (millis() - t1Local < 20000);

  Dc1p = (float) Dc1p / (float) contaP1;
  Dc1m = (float) Dc1m / (float) contaM1;
  T1   = Dc1p + Dc1m;

  Dc2p = (float) Dc2p / (float) contaP2;
  Dc2m = (float) Dc2m / (float) contaM2;
  T2   = Dc2p + Dc2m;
 
  display.clearDisplay();
  display.setCursor(1,1);
  display.print("Frequencias e Duty:");
  display.setCursor(1,10);
  display.print("Led: ");
  display.print(T1);
  display.print(" ms, ");
  display.print((int) (100.0 * (float) Dc1p / (float) T1));
  display.print(", ");
  display.print((int) (100.0 * (float) Dc1m / (float) T1));

  display.setCursor(1,20);
  display.print("Ldr: ");
  display.print(T2);
  display.print(" ms, ");
  display.print((int) (100.0 * (float) Dc2p / (float) T2));
  display.print(", ");
  display.print((int) (100.0 * (float) Dc2m / (float) T2));
 
  display.display();
}
```

#### Para o caso do foto diodo BPW34

![freqLed03_Esquemático](https://github.com/evyaugusto/trabalhos/assets/91223573/932f9b5b-517d-4d71-819c-f40a03299a43)


```
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

Adafruit_SSD1306 display = Adafruit_SSD1306();

void calibra();
//SDA --> A4
//SCL --> A5

int volPWM=0;
int valor_pot=0, maxValorLuz;
int pinLed=2;
int pinLed2=3;
int pinoBot=4;
unsigned long t1, t2, ttemp, tBpw, tBpwOld, dt = 60;
bool estado = false, estadoBpw = false, estadoBpwOld = false;
bool teste = false;

int pinoSensorLuz = A2;          	 
int valorLuz = 0;
int sitBotao = 0;

unsigned long t1Local, Dc1p, Dc2p, Dc1m, Dc2m, T1, T2;
unsigned long contaP1, contaM1, contaP2, contaM2;

void setup() {
  Wire.begin();
  display.begin(SSD1306_SWITCHCAPVCC, 0x3C);
  display.setTextColor(WHITE);
  display.setTextSize(1);
  display.clearDisplay();
 
  Serial.begin(57600);
  pinMode(pinLed,OUTPUT);
  pinMode(pinLed2,OUTPUT);
  pinMode(pinoBot, INPUT);
  t1 = millis();
  calibra();
}

void calibra(){
  int conta, acumula;
 
  display.clearDisplay();
  display.setCursor(1,1);
  display.print("calibrando ...");
  display.display();
 
  t1Local = t1;
  maxValorLuz = 0;
  acumula 	= 0;
  conta   	= -3;

  do{
   t2 = millis();
   if (t2 - t1 >= 1000){
  	t1 = t2;
  	digitalWrite(pinLed,estado);
  	estado   = !estado;
 	 
  	Serial.println(maxValorLuz);	 
  	conta++;
  	if (conta > 0) acumula += maxValorLuz;
	}
	valorLuz  = analogRead(pinoSensorLuz);
	//Serial.println(valorLuz);
	if (valorLuz > maxValorLuz) maxValorLuz = valorLuz;
  } while (millis() - t1Local < 20000);
 
  maxValorLuz = acumula / conta;
  Serial.print("valor medio = ");
  Serial.println(maxValorLuz);

  display.clearDisplay();
  display.setCursor(1,1);
  display.print("calibracao:");
  display.setCursor(1,10);
  display.print("Max. val escuro = ");
  display.print(maxValorLuz);
 
  maxValorLuz *= 0.7079;  //-3db --> 10^(-3.0/20.)
  Serial.print("-3db = ");
  Serial.println(maxValorLuz);

  display.setCursor(1,20);
  display.print("-3db = ");
  display.print(maxValorLuz);
  display.display();
}

void loop() {
  // put your main code here, to run repeatedly:
  //t2 = micros();
  t2 = millis();
  valor_pot = analogRead(A0);
  volPWM	= map(valor_pot,0,1023,1,512);
  if (t2 - t1 >= volPWM){
	t1 = t2;
	digitalWrite(pinLed,estado);
	//Serial.println(t2, estado);
	estado = !estado;
  }
 
  valorLuz  = analogRead(pinoSensorLuz);
  if(valorLuz>maxValorLuz)
  {
	digitalWrite(pinLed2,HIGH);
  }
  else
  {
	digitalWrite(pinLed2,LOW);
  }
  sitBotao = digitalRead(pinoBot);
  if (sitBotao == HIGH) CalculaFeq();
}

void CalculaFeq(){
 
  display.clearDisplay();
  display.setCursor(1,1);
  display.print("Ajustando Freq ...");
  display.display();

  t1Local = millis();
  do {
	t2 = millis();
	if (t2 - t1 >= volPWM){
  	t1 = t2;
  	digitalWrite(pinLed,estado);
  	estado = !estado;
	}
    
	valorLuz  = analogRead(pinoSensorLuz);
	if(valorLuz>maxValorLuz)  {
  	digitalWrite(pinLed2,LOW);
  	estadoBpw = true;
	} else   {
  	digitalWrite(pinLed2,HIGH);
  	estadoBpw = false;
	}    
  } while (millis() - t1Local < 20000);
 
  tBpw	= millis();
  tBpwOld = tBpw;
  estadoBpwOld = estadoBpw;
 
  display.clearDisplay();
  display.setCursor(3,10);
  display.print("Calc. Freq. ...");
  display.display();
 
  Dc1p = 0;
  Dc2p = 0;
  Dc1m = 0;
  Dc2m = 0;

  contaP1 = 0;
  contaM1 = 0;
  contaP2 = 0;
  contaM2 = 0;

  t1Local = t1;
  do {
	t2 = millis();
	if (t2 - t1 >= volPWM){
  	ttemp = t1;
  	t1	= t2;
  	digitalWrite(pinLed,estado);
  	if (estado == true){
    	Dc1p += t2 - ttemp;
    	contaP1 += 1;
  	} else {
    	Dc1m += t2 - ttemp;
    	//Serial.println(t2 - ttemp);
    	contaM1 += 1;
  	}
  	estado = !estado;
	}
    
	valorLuz  = analogRead(pinoSensorLuz);    
    
	if(valorLuz>maxValorLuz)  {
  	digitalWrite(pinLed2,LOW);
  	estadoBpw = false;
	} else   {
  	digitalWrite(pinLed2,HIGH);
  	estadoBpw = true;
	}

	if (estadoBpwOld != estadoBpw){
  	tBpwOld = tBpw;
  	tBpw = millis();
  	if (estadoBpwOld) {
    	Dc2p += tBpw - tBpwOld;
    	contaP2 += 1;
  	} else{
    	Dc2m += tBpw - tBpwOld;
    	contaM2 += 1;
  	}
  	estadoBpwOld = estadoBpw;
	}
    
  } while (millis() - t1Local < 20000);

  Dc1p = (float) Dc1p / (float) contaP1;
  Dc1m = (float) Dc1m / (float) contaM1;
  T1   = Dc1p + Dc1m;

  Dc2p = (float) Dc2p / (float) contaP2;
  Dc2m = (float) Dc2m / (float) contaM2;
  T2   = Dc2p + Dc2m;
 
  display.clearDisplay();
  display.setCursor(1,1);
  display.print("Frequencias e Duty:");
  display.setCursor(1,10);
  display.print("Led: ");
  display.print(T1);
  display.print(" ms, ");
  display.print((int) (100.0 * (float) Dc1p / (float) T1));
  display.print(", ");
  display.print((int) (100.0 * (float) Dc1m / (float) T1));

  display.setCursor(1,20);
  display.print("bpw34: ");
  display.print(T2);
  display.print(" ms, ");
  display.print((int) (100.0 * (float) Dc2p / (float) T2));
  display.print(", ");
  display.print((int) (100.0 * (float) Dc2m / (float) T2));
 
  display.display();
}
```

## O sensor de cores
![image](https://github.com/evyaugusto/trabalhos/assets/91223573/996a51d6-caeb-4054-b769-4b994d69d04a)


Para montagem devem ser seguidos os seguintes passos:
1. Coloque o Arduino NANO no centro, próximo a um dos extremos da protoboard MB102.
2. No outro extremo do MB102 coloque a fonte de energia respeitando a polaridade: positivo no trilho vermelho e negativo na trilha azul.
3. Entre o Arduino e a fonte de tensão, coloque o LED RGB de 4 pinos. 
4. Ligue o terminal (perna) mais comprido do LED RGB ao trilho azul, caso o RGB seja do tipo cátodo comum, ou ao trilho vermelho, caso seja do tipo ânodo comum.
5. Identifique cada terminal do RGB segundo a seguinte ordem: terminal do LED vermelho, terminal do cátodo ou anodo (, terminal do LED verde e terminal do LED azul.
6. Lige o terminal do LED vermelho ao pino D5 do Arduino via uma resistência de 

### Programação do Arduino

![detetorCor_Esquemático](https://github.com/evyaugusto/trabalhos/assets/91223573/612e00c9-51b4-4d35-bc16-70d5889633cb)

```
#include <Wire.h>
#include "Adafruit_TCS34725.h"

#define redpin 8
#define greenpin 9
#define bluepin 10

#define commonAnode false

// our RGB -> eye-recognized gamma color
byte gammatable[256];

Adafruit_TCS34725 tcs = Adafruit_TCS34725(TCS34725_INTEGRATIONTIME_50MS, TCS34725_GAIN_4X);

void setup() {
  Serial.begin(9600);

  if (tcs.begin()) {
  } else {
	Serial.println("No TCS34725 found ... check your connections");
	while (1); // halt!
  }

  pinMode(redpin, OUTPUT);
  pinMode(greenpin, OUTPUT);
  pinMode(bluepin, OUTPUT);

  for (int i=0; i<256; i++) {
	float x = i;
	x /= 255;
	x = pow(x, 2.5);
	x *= 255;

	if (commonAnode) {
  	gammatable[i] = 255 - x;
	} else {
  	gammatable[i] = x;
	}
  }
}

void loop() {
  float red, green, blue;
 
  tcs.setInterrupt(false);

  delay(60);

  tcs.getRGB(&red, &green, &blue);
 
  tcs.setInterrupt(true);  // turn off LED

  Serial.print("R:\t"); Serial.print(int(red));
  Serial.print("\tG:\t"); Serial.print(int(green));
  Serial.print("\tB:\t"); Serial.print(int(blue));
  Serial.print("\n");

  analogWrite(redpin, gammatable[(int)red]);
  analogWrite(greenpin, gammatable[(int)green]);
  analogWrite(bluepin, gammatable[(int)blue]);
}
```

