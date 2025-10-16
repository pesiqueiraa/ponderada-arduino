## Parte 1 - Blink Led Interno

## Vídeo do Led Interno Piscando

<img src="assets\video_arduino.gif">


## Parte 2 - Blink Led Externo

<br>
<br>

<div style="text-align: center;">
<img title="Led Interno" src="assets\tinkercad.png" style="width: 70%;">
</div>

&ensp; Link para execução do TinkerCad <a name="TinkerCad" href="https://www.tinkercad.com/things/j4W7TH2jouV/editel?returnTo=%2Fdashboard&sharecode=IMRNSsydgrPT9QHIlDAx3wlgIo-WY8tc1X14-3l_bJY">

## Código da execução da ponderada
```C
void setup() {
  // Configuração
  pinMode(LED_BUILTIN, OUTPUT); //
}

void loop() {
  // Liga o LED (manda o valor máximo/energia para o pino 10)
  digitalWrite(LED_BUILTIN, HIGH); 

  // Espera 1 segundo
  delay(500); 

  // Desliga o LED (manda o valor mínimo/tira a energia do pino 10)
  digitalWrite(LED_BUILTIN, LOW); 

  // Espera 1 segundo
  delay(500); 
}
```


<br>
<br>
