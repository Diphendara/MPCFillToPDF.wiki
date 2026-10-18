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
<img width="1307" height="765" alt="1" src="https://github.com/user-attachments/assets/2eb20e0e-a6f2-41ac-af71-cfcf82800a78" />

![alt](url)
0. Selector de TCG

1. Para subir XML de MPCFill

2. Para añadir Decks desde URL, una vez lo abres te sale que webs están aceptadas

3. Añadir deck desde una lista, habrá que seleccionar que TCG se sube

4. Resumen de los decks subidos, ahí podrás gestionar cantidad, sideboard, ver las listas etc

5. Botón para generar los PDFs

6. Sección donde subir las imagenes locales para rellenar huecos o proxys personalizados por ejemplo.

7. Resumen de todo lo subido


Notas / FAQ:
- La pestaña de configuracion puede: Cambiar donde acabarán los PDFs, el tamaño maximo de los PDFs y las lineas de corte.
- Siempre se va a intentar generar los mínimos PDFs posibles.
- Si varios XMLs pueden autocompletar los huecos de otro, como en el ejemplo al de 4 le faltan 5 cartas, y al de 95 le faltan 4 cartas, esto va a generar un PDF único de 99 cartas para que no te cobren de más.
- Si un PDF va a pasar de los 500Mb (máximo que permite subir Copisteria Soriano) se detecta y se va a separar en varias partes, esto no afecta en nada, simplemente es más cómodo y generará un .txt especificando cuales se han fusionado
- Si se descargan MUCHAS imágenes desde XML puede que te de error porque google puede tener un falso positivo de "bot" (MPCFill usa google drive)


