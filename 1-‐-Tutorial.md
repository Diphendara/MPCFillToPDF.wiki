## Aquí vamos a explicar como utilizar el programa, es muuuy sencillito.

1. Descargar el .exe del ultimo release -> https://github.com/Diphendara/MPCFillToPDF/releases 
2. Darle doble click al .exe
3. Apretar el botón "Seleccionar XMLs..." y seleccionar el/los XMLs de [MPCFill](https://mpcfill.com/) que quieras transformar en PDF (Si intentas subir un número total de cartas que no es múltiplo de 9 quedarán huecos libres, y te cobran por páginas no por cartas, así que el programa te avisará)
4. Darle al botón de "Generar PDF" y esperar, este proceso realiza lo siguiente y puede tardar (y lo va a hacer, es normal):
- Descarga **todas** las imágenes
- Recorta las imágenes 
- Monta el PDF

5. [Subir el PDF a la web de la copistería](https://github.com/Diphendara/MPCFillToPDF/wiki/2-%E2%80%90-Subida-a-la-web-de-la-copister%C3%ADa)


## Explicación de cada sección
<img width="1235" height="866" alt="Sin título-2" src="https://github.com/user-attachments/assets/4f58a718-b534-4a06-96a9-d3848c617fa2" />

0. Selector de TCG

1. Sección donde subir los XML de MPCFill o la URL, indica la cantidad de cartas

    1.1 Puedes ver una preview del XML, seleccionar si imprimir o no el sideboard

2. Sección para subir imagenes desde local

    2.0 Lo de "Recortar bordes extra" es por si quieres recortar los típicos bordes de MPCFill

    2.1 Sección donde subir las partes traseras para las cartas de local

    2.2 Sección donde subir las partes frontales de las cartas de local

3. Generar PDF para Soriano o sin partes de atrás

4. Barra de proceso, con texto indicador a la izquierda 

5. Botón para cambiar donde acaban los PDFs generados 

6. Resumen de los datos y donde indica que huecos quedarán cuando se generen los PDFs



Notas / FAQ:

- Siempre se va a intentar generar los mínimos PDFs posibles.
- Si varios XMLs pueden autocompletar los huecos de otro, como en el ejemplo al de 4 le faltan 5 cartas, y al de 95 le faltan 4 cartas, esto va a generar un PDF único de 99 cartas para que no te cobren de más.
- Si un PDF va a pasar de los 500Mb (máximo que permite subir Copisteria Soriano) se detecta y se va a separar en varias partes, esto no afecta en nada, simplemente es más cómodo y generará un .txt especificando cuales se han fusionado
- Si se descargan MUCHAS imágenes desde XML puede que te de error porque google puede tener un falso positivo de "bot" (MPCFill usa google drive)


