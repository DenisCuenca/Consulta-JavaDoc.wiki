# Que es javaDoc.?
Es un mecanismo de Java que se utiliza para documentar el código fuente. 
Documentar un proyecto es fundamental de cara a su futuro mantenimiento. Cuando
programamos una clase, debemos generar documentación lo suficientemente detallada sobre ella
como para que otros programadores sean capaces de usarla sólo con su interfaz. No debe existir
necesidad de leer o estudiar su implementación.


# Cual es la utilidad de JavaDoc.?
 Una de sus utilidades es para la comprensión del desarrollo. 
Básicamente javadoc es un programa, que toma lo comentarios que se colocan en el código con marcas especiales y construye un archivo HTML con clases, métodos y la documentación que corresponde. Este HTML tiene el formato de toda la documentación estándar de Java provista por Sun.

# Formato de los comentarios JavaDoc.
JavaDoc están destinados a describir, principalmente, clases y métodos. Como están pensados para que otro programador los lea y utilice la clase (o método) correspondiente, se decidió fijar al menos parcialmente un formato común, de forma que los comentarios escritos por un programador resultaran legibles por otro. 


# Comentarios comunes:
Los comentarios comunes en java están divididos en los comentarios de una linea los cuales como su nombre lo indica se untilizan cuando se necesita decir algo corto, y se los ubica después de doble slash "// Comentario de una linea".

Los comentarios largos se utilizan cuando se necesita hacer una explicación más amplia. Se los ubica entre slash y asteriscos que declaran el inicio y final del comentario de la siguiente manera: 
/*... Este es un ejemplo de comentario largo...*/


# Java tags:
Los comentarios JavaDoc deben incluir unos indicadores especiales, que comienzan siempre por '@' y se suelen colocar al comienzo de línea. 
1. @author nombreDelAutor descripción.
  Indica quién escribió el código al que se refiere el comentario. Si son varias personas se escriben los nombres separados por comas o se repite el 
  indicador, según se prefiera. Es normal incluir este indicador en el comentario de la clase y no repetirlo para cada método, a no ser que algún método 
  haya sido escrito por otra persona.
2. @version númeroVersión descripción.
   Si se quiere indicar la versión. Normalmente se usa para clases, pero en ocasiones también para métodos.
3. @param nombreParámetro descripción.
   Para describir un parámetro de un método.
4. @return descripción.
   Describe el valor de salida de un método.
5. @see nombre descripción. Cuando el trozo de código comentado se encuentra relacionada con otra clase o método, cuyo nombre se indica en nombre.
6. @throws nombreClaseExcepción descripción. Cuando un método puede lanzar una excepción ("romperse" si se da alguna circunstancia) se indica así.
7. @deprecated descripción. Indica que el método (es más raro encontrarlos para una clase) ya no se usa y se ha sustituido por otro.

# División de los comentarios.
Los comentarios escritos sobre la clase se pueden dividir en tres párrafos:
- El primer párrafo: una descripción resumida, una oración que explica el papel de la clase, comenzando con <p> y terminando con ".".
- El segundo párrafo: descripción detallada, descripción detallada del rol de la clase, puede escribir varios párrafos, todos comienzan con <p> y 
  terminan con ".". Se pueden agregar ejemplos de cómo usar la clase, y los ejemplos se incluyen con <pre> </pre>.
- El tercer párrafo, anotación del documento, se usa para que @author marque al autor, @since para marcar el número de versión inicial del documento, el 
  número de versión actual de @version

bibliográfica:
1. Javadoc. (s. f.). ECURED. Recuperado 2 de junio de 2021, de https://www.ecured.cu/Javadoc
2. R, C. (2005). Uso de JavaDoc. Programación - RafaC. http://gpd.sip.ucm.es/rafa/docencia/programacion/tema1/javadoc.html
3. Rodríguez, A. (s. f.). Documentar proyectos Java con Javadoc. aprenderaprogramar.com. Recuperado 2 de junio de 2021, de https://www.aprenderaprogramar.com/index.php?option=com_content&view=article&id=646:documentar-proyectos-java-con-javadoc-comentarios-simbolos-tags-
4. ORACLE. (s. f.). Javadoc. ORACLE docs. Recuperado 1 de junio de 2021, de https://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html