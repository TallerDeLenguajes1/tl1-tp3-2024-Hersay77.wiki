# Trabajo Practico N°3

## 6) ¿Qué es una wiki?¿Para que suele usarse? Investigue, cómo usar la wiki del github. Cargue en la wiki de su repositorio todas las respuestas.
Wiki es un concepto que se utiliza en el ámbito de Internet para referirse a las páginas web cuyos contenidos pueden ser editados por múltiples usuarios a través de cualquier navegador. Dichas páginas, por lo tanto, se desarrollan a partir de la colaboración de los internautas, quienes pueden agregar, modificar o eliminar información.
El término wiki procede del hawaiano wiki wiki, que significa “rápido”, y fue propuesto por Ward Cunningham. La noción se popularizó con el auge de Wikipedia, una enciclopedia libre y abierta que se ha constituido como uno de los sitios más visitados de la Web.


### CARACTERÍSTICAS DEL FORMATO WIKI
El formato wiki es muy útil para la difusión de conocimientos y el trabajo en equipo. Es habitual que los wikis incluyan un historial de cambios: de esta forma es posible regresar a un estado anterior (en caso que las modificaciones realizadas no sean correctas) y corroborar quién concretó cada cambio en la información.
Una de las grandes ventajas de un wiki es la facilidad para crear páginas de forma instantánea, sin necesidad de preocuparse por el diseño y otras cuestiones relacionadas con la estética y la organización de la información. Muchos wikis crean hipervínculos y páginas de manera automática cuando el usuario escribe una palabra o frase de cierta forma (en mayúsculas y sin espacio, entre dos corchetes, etc.).
Entre las distintas formas de visualizar un wiki para su edición, se encuentran el código fuente (un texto plano), el HTML (renderizado a partir del código fuente) y la plantilla (que establece cómo se disponen los elementos comunes en todas las páginas
### PRINCIPALES VENTAJAS
* son muy útiles ya que dan a sus usuarios la posibilidad de crear y optimizar páginas de manera instantánea, brindándoles mucha flexibilidad y libertad. Gracias a esto, se han convertido en un formato muy popular, que se beneficia de los infinitos aportes de la comunidad;
* es esperable que el contenido de los wikis sea vigente, aunque esto depende de varios factores, como ser la popularidad de la materia que tratan;
* vuelven muy sencilla la revisión del trabajo antes de la publicación;
* en un ámbito estudiantil, incentivan a los alumnos gracias a combinar el aprendizaje con el uso de la tecnología, y los motiva a trabajar en grupo;
* dado que varios autores pueden colaborar en la redacción de un mismo artículo, los wikis ponen el contenido en primer plano, dejando menos lugar al divismo;
* se trata de una plataforma sencilla de utilizar, pero con la fuerza suficiente para redefinir la manera en la que se estudia y se comparte el conocimiento;
* dependiendo del proyecto, son económicos de crear y de mantener;
* ofrecen la posibilidad de escribir cada artículo en diferentes idiomas. Una vez publicados, usuarios de todo el mundo pueden acceder con facilidad a la versión de su interés, dado que cada una puede mostrar los enlaces a las restantes.
### DESVENTAJAS DE UN WIKI
* dado que se trata de un servicio disponible en forma gratuita y libre para cualquier usuario de la Red, brindándoles la posibilidad de crear y modificar la información a su gusto, la veracidad de los artículos se ve afectada. Sin embargo, a pesar de los constantes actos de vandalismo a sitios como Wikipedia, existen diversas técnicas de control, tarea en la cual también se puede involucrar la comunidad;
* muchas veces, el contenido infringe los derecho de otro autor (por ejemplo, citando sin permiso frases textuales);
* la múltiple autoría acarrea diferencias en el estilo literario, en el enfoque del texto (que puede estar relacionado con cuestiones culturales) y en la calidad de la redacción: es común encontrar artículos que constan de párrafos bien escritos combinados con auténticas pesadillas ortográficas y gramaticales.
### En GitHub
Cada repositorio en GitHub.com viene equipado con una sección para alojar documentación, llamada wiki. Puede utilizar la wiki de su repositorio para compartir contenido extenso sobre su proyecto, como cómo usarlo, cómo lo diseñó o sus principios básicos. Un archivo README indica rápidamente qué puede hacer su proyecto, mientras que puede usar una wiki para proporcionar documentación adicional.
Con los wikis, puedes escribir contenido como en cualquier otro lugar de GitHub. Usamos nuestra biblioteca de marcado de código abierto para convertir diferentes formatos a HTML, por lo que puede elegir escribir en Markdown o cualquier otro formato compatible.
Puede utilizar Markdown para agregar expresiones matemáticas, diagramas, mapas y modelos 3D renderizados a su wiki. Para obtener más información sobre cómo crear expresiones matemáticas renderizadas.
Si crea un wiki en un repositorio público, el wiki estará disponible para el público. Si crea un wiki en un repositorio privado, solo las personas con acceso al repositorio podrán acceder al wiki. 
Puede editar wikis directamente en GitHub o puede editar archivos wiki localmente. De forma predeterminada, solo las personas con acceso de escritura a tu repositorio pueden realizar cambios en los wikis, aunque puedes permitir que todos en GitHub.com contribuyan a un wiki en un repositorio público. 

### 7) En la Wiki de su repositorio: explique con sus propias palabras cuál es la diferencia entre memoria dinámica y estática. ¿Cuáles son las características de cada una? ¿En qué casos se debe usar cada una?
La memoria estática es una memoria fija que no cambia cuando se ejecuta el programa, la usan las variables cuando el tamaño de los datos se conoce, estas ocupan un lugar en el sector del recurso de memoria llamada segmento de datos.
No se puede liberar manualmente, se libera automáticamente cuando se cierra el programa.
Se la debe usar cuando no se necesita flexibilidad en memoria y se necesita un acceso rápido, al igual que cuando el tamaño de datos es conocido.

En cambio la memoria dinámica es una memoria flexible durante la ejecución del programa, se la asigna con funciones como malloc, calloc y realloc, se le asigna a variables cuyo tamaño no se conoce, ocupan lugar en el heap del recurso de memoria.
Se liberan manualmente por el programador con la función free.
Se la debe usar cuando los datos no son conocidos con anterioridad, cuando se necesita flexibilidad y para estructura de datos como listas enlazadas, árboles, colas, pilas donde los datos pueden cambiar durante la ejecución..


