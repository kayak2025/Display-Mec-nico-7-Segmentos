/* # Display-Mec-nico-7-Segmentos
Para utilizar copie e cole o código no Arduino IDE e faça a montagem do display passo a passo.
Passo 1: Conectar o 5V e o GND do arduino na protoboard.
Passo 2: Conecte os servomotores em seus respectivos pinos, sendo eles: 2, 3, 4, 5, 6, 7 e 8.
Passo 3: Conecte os cabos negativos e positivos nos servomotores para garantir a alimentação de energia, sendo o cabo marrom o negativo e o vermelho positivo.
Passo 4: Não esqueça de conferir a fonte de alimentação de energia, somente os 5V não são suficientes para suprir todos os servomotores
AUTOR: Kayque de A. Grava
DATA: 17/11/2025
FUNÇÃO:Display mecânico de 7 segmentos feito com Servomotores para exibir dígitos de 0 à 9.
*/


// CÓDIGO
#include <Servo.h>
//Cria 7 objetos de Servo
Servo servo[7];
//Define o pino dos servos
int servoPins [7] = {2, 3, 4, 5, 6, 7, 8};
// Define as posições
int POS_0 = 0;
int POS_90 = 90;
int POS_180 = 180;
//Define o ângulo dos servos para formar os dígitos 0-9
int digitAngles[10][7] = {
//s1, s2, s3, s4, s5, s6, s7,
{90, 0, 90, 90, 90, 90, 90}, //0
{0, 0, 180, 180, 0, 90, 90}, //1
{90, 90, 90, 180, 90, 90, 180}, //2
{90, 90, 90, 180, 0, 90, 90}, //3
{0, 90, 180, 90, 0, 90, 90}, //4
{90, 90, 90, 90, 0, 0, 90}, //5
{90, 90, 90, 90, 90, 0, 90}, //6
{90, 90, 180, 180, 0, 90, 90}, //7
{90, 90, 90, 90, 90, 90, 90}, //8
{90, 90, 90, 90, 0, 90, 90}, //9
};
 
void setup() {
// Coloca todos os servos
for (int i = 0; i < 7; i++) {
servo[i].attach(servoPins[i]);
}
 
// Começa a comunicação Serial
Serial.begin(9600);
Seria.println("7-segment Servo Display Starting...");
}
 
void loop() {
for (int digit = 0; digit < 10; digit++) {
Serial.print ("Displaying digit: ");
Serial.println(digit);
 
 
for (int i = 0; i < 7; i++) {
servo[i].write(digitAngles[digit][i]);
}
 
delay(4000); //espera 4 segundos antes de mostrar o próximo número
}
