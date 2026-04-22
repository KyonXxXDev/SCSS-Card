## Preguntas

1. ¿Por qué conviene separar estructura, archivo fuente y archivo compilado?
- El archivo fuente es como escribimos en .scss o .less y el archivo compilado es el .css que interpreta el navegador.

2. ¿Qué ventaja tiene trabajar con archivos ordenados y claramente nombrados?
- Contar con archivos ordenados y nombrados nos permiten poder encontrar más facilmente lo que necesitamos modificar. Algunas metodologías son: BEM, OOCSS, SMACSS, ITCSS, Atomic CSS, Utility-First CSS.

3. ¿Qué problema resuelve una variable en un proyecto web?
- Una variable nos permite reutilizar valores en diferentes partes del código, así no nos vemos obligados a escribir el mismo valor en diferentes partes del código.

4. ¿Qué diferencia hay entre repetir un valor y reutilizarlo con una variable?
- Repetir un valor es escribir el mismo valor en diferentes partes del código, mientras que reutilizarlo con una variable es escribir el valor una vez y usarlo en diferentes partes del código.

5. ¿Qué ventaja tiene centralizar estos valores en variables?
- Centralizar los valores en variables nos permiten modificar de forma más rápida y sencilla los valores que se repiten en diferentes partes del código.

6. ¿Qué cambiaría si el proyecto creciera a varias tarjetas o componentes?
- Si el proyecto creciera a varias tarjetas o componentes, tendríamos que repetir los valores en diferentes partes del código, lo que haría que el código fuera más difícil de mantener.

7. ¿Qué ventaja tiene anidar estilos dentro del componente?
- Anidar con .scss o .less y/o hasta css moderno nos permite tener un orden de los estilos que aplicamos en cada contenedor padre y sus hijos. 

8. ¿Qué diferencia de legibilidad encuentras frente a CSS plano?
- La compilación de las variables y tener que utilizar una dependencia externa como es npx sass para que nuestro navegador pueda interpretar el código. 

9. ¿Qué archivo interpreta el navegador?
- El navegador interpreta el .css para poder mostrar los estilos en la página web.

10. ¿Por qué el flujo correcto es escribir → compilar → usar?
- Primero ordenas tus estilos en .scss, luego los compilas a .css y finalmente el navegador interpreta el .css para mostrar los estilos en la página web. Esto es correcto porque el navegador no puede interpretar .scss o .less.

11. ¿Qué evidencia confirma que se aplicó un preprocesador en el proyecto?
- El archivo style.css.map que se genera al compilar el .scss.

12. ¿Qué ventaja práctica observaste frente al uso de CSS plano?
- La ventaja práctica que se observa son las variables, anidación y la posibilidad de reutilizar valores. Esto con fines de trabajar en proyectos legacy que siguen utilizando .scss o .less.

13. ¿Por qué es importante mantener orden en un proyecto de estilos?
- Es importante mantener orden en un proyecto de estilos para poder encontrar más facilmente lo que necesitamos modificar.

14. ¿Qué diferencia existe entre cambiar la apariencia y mejorar la estructura del código?
- Cambiar la apariencia es modificar los estilos de la página web, mientras que mejorar la estructura del código es modificar el código para que sea más fácil de mantener a medida que escala el proyecto.

15. ¿Qué ventaja tiene usar preprocesadores cuando el sitio crece?
- La ventaja es la mantebilidad que ofrece al proyecto, y la facilidad de modificar en una sola parte del código para que se refleje en toda la página web.

16. ¿Cómo se conecta esta práctica con el logro de la unidad?
- La unidad se centra en la importancia de la organización y estructura del código, y cómo los preprocesadores nos ayudan a lograrlo.

![Presentación web](image.png)

## Explicación breve

Primero se genero un archivo package.json con el comando npm init -y.
Luego se instalo sass con el comando npm install sass.
Finalmente se ejecuto el comando npx sass --watch style.scss style.css para que se compile el .scss a .css.