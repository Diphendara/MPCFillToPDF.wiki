## Aquí vamos a explicar como utilizar el programa, es muuuy sencillito.

1. Descargar el .exe del ultimo release -> https://github.com/Diphendara/MPCFillToPDF/releases 
2. Darle doble click al .exe
3. Apretar el botón "Seleccionar XMLs..." y seleccionar el/los XMLs de [MPCFill](https://mpcfill.com/) que quieras transformar en PDF (Si intentas subir un número total de cartas que no es múltiplo de 9 quedarán huecos libres, y te cobran por páginas no por cartas, así que el programa te avisará)
4. Darle al botón de "Generar PDF" y esperar, este proceso realiza lo siguiente y puede tardar (y lo va a hacer, es normal):
- Descarga **todas** las imágenes
- Recorta las imágenes 
- Monta el PDF

5. [Subir el PDF a la web de la copistería](https://github.com/Diphendara/MPCFillToPDF/wiki/Subida-a-la-web-de-la-copister%C3%ADa)



Notas:
- Siempre se va a intentar generar los mínimos PDFs posibles.
- Si varios XMLs pueden autocompletar los huecos de otro, como en el ejemplo al de 4 le faltan 5 cartas, y al de 95 le faltan 4 cartas, esto va a generar un PDF único de 99 cartas para que no te cobren de más.
- Si un PDF va a pasar de los 500Mb (máximo que permite subir Copisteria Soriano) se detecta y se va a separar en varias partes, esto no afecta en nada, simplemente es más cómodo y generará un .txt especificando cuales se han fusionado

<img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/8991d451-e7ed-4ebe-8fd7-ccc251aca924" />

