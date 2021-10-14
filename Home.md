int sw=4;
int outputCLK =2;
int outputDT =3;
int most=1;
int ezelott=1;
int szamlalo=0;

void setup() {
Serial.begin(9600);
Serial.println("Encoder kezelő program!");
for(int i=2;i<=4;i++) pinMode(i, INPUT_PULLUP);
}

void loop() {
  if (digitalRead(sw)==0) szamlalo=0;
most=digitalRead(outputCLK);
if (most  != ezelott)
{
//Serial.println("Tekerés van!!!");
if(digitalRead (outputDT) !=most){szamlalo++;
}

else{
  szamlalo--;
}
szamlalo=constrain(szamlalo,-10,10);
Serial.println(szamlalo);
} 
ezelott=most;

/*for(int i=2;i<=4;i++){
  Serial.print(digitalRead(i));
  Serial.print("; ");

}
Serial.println("");*/
}
