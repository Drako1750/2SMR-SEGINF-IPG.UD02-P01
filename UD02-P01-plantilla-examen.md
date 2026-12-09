# UD02 - Criptografía
## Prueba práctica evaluable

- **Nombre y apellidos:** Iker Pérez García
- **Grupo:** 2SMR
- **Fecha:** 09/12/2026
- **Sistema usado:** Kali / Windows

## Tarea 1 · César
- **Clave:** 17
- **Mensaje en claro:** LA CRIPTOGRAFIA PROTEGE LA CONFIDENCIALIDAD DE LA INFORMACION
- **Cómo la he encontrado:** La he encontrado usando la herramienta de descifrado CyberChef introduciendole el input que seria el mensaje cifrado, y añadiendo la operacion rot13 e ir probando de 1 en 1 hasta el 25, hasta ver un mensaje claro, en el 17 encontre la clave que lo descifraría.

![tarea1](tarea1.png)

## Tarea 2 · Vigenère
- **Mensaje en claro:**EL CIFRADO SIMETRICO USA UNA SOLA CLAVE
- **Operación usada:** Vigenère Decode
- **¿Por qué es más difícil de romper que César?:** Porque al poderse cifrar cada letra con una letra distinta, hace que una letra por ejemplo a, se descifre como h, g, o, segun la clave, lo que dificulta mucho la fuerza bruta.

![tarea2](tarea2.png)

## Tarea 3 · Cifrado simétrico
```
(comandos usados)
```
- **¿Qué algoritmo indica el archivo cifrado?:** 
- **Problema al enviarlo a otra persona:** Que igual que puede un sniffer pillar el mensaje cifrado, puede pillar también la clave al mandarla.

![tarea3](tarea3.png)
![tarea3.1](tarea3.1.png)
## Tarea 4 · Integridad
| Archivo | SHA-256 | ¿Coincide? |
|---|---|---|
| presupuesto_1.txt |0ECE324A971EF54E8A856A72E729784A31D995575C75089F0CF020D3496F9B02 |Si coincide|
| presupuesto_2.txt |48468C381FD8331D93C38A05E7FCF8E37BB634BA917CD68AF0F61465EA38824D |No|
| presupuesto_3.txt |B0E420FA0F1B13A8039838143B1905C55E768F8F2138A4CA4D01AF1B8D588A95 |No|

- **Presupuesto auténtico:** El presupuesto auténtico es el presupuesto 1.
- **Qué se ha modificado en los otros:** La cifra de importe total.
- **Propiedad del hash y por qué otro canal:** El hash hace un resumen de los archivos, una minima modificacion cambia por completo el hash lo que te permite ver si ha sido cambiado aunque sea un caracter. Es importante enviarlo por otro canal, ya que alguien podria modificarlo por el camino entonces si alguien te manda un archivo, y te lo modifican por el medio, pides el hash para comprobar, pero si te lo envian por el mismo canal, el mismo atacante puede coger el hash de quien te lo envia y modificarlo para poner el de su archivo haciendote pensar que el archivo esta correcto.

![tarea4](tarea4.png)

## Tarea 5 · Mensaje cifrado y firmado
```
(comandos usados)
```
- **Huella de la clave del profesor/a:**  ¿Coincide con la de la pizarra? Sí / No
- **Clave usada para cifrar:**
- **Clave usada para firmar:**
- **Clave con la que el profesor/a descifra:**
- **Clave con la que el profesor/a verifica la firma:**

![tarea5](tarea5.png)
