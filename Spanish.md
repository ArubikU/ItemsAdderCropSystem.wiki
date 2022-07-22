
**Porque debería comprar el addon /plugin ?**
> El addon viene con un paquete de 24 plantas que tiene sus 4 stages 
> Agrega un sistema de eventos y partículas bastante interesante para poder agregar mensajes o efectos al rellenar el agua o cuando crezca lo que se te ocurra
> El rendimiento del plugin es bastante optimo y mejorado para evitar lag sucesivo
**Donde puedo obtener soporte?**
> Puedes escribir directo al md de discord "Ayane#2372" o abrir un ticket en el github https://github.com/ArubikU/IssuesAndTicket
# Creación de Plantas
## Ideas base
Primero debes recordar que todo lo que hagas con las plantas debe tener el mismo prefix en el caso de querer crear una planta de "tomato" deberas usar eso para todo lo que crees para el plugin. dato el namespace debe ser el mismo entre estados y items de la planta. puede usar distintos namespaces pero no cambiar entre estados.

## Estados
### Creando un estado
Usando en "prefix" y "namespace" crearas un bloque del tipo "REAL_WIRE" 
(Los otros transparentes no están verificados su correcto funcionamiento) 
*recuerda el namespace del estado y la semilla debe ser el mismo*

Continuando con la creación del estado tomaremos como ejemplo la planta "pepper" del pack default

![image](https://user-images.githubusercontent.com/102335860/180451066-21df310b-41b0-434a-960d-e8df1f63ae42.png)

Como se puede ver usa el prefix "pepper" y el namespace "croper" 
El formato de lo estados seria "prefix"_stage_"<numero_de_estado>
Todo el bloque es por lo demas puede ser cambiado el modelo puede ser el que tu desees pero hay 2 sugerencias que te recomendamos
cancel_drop: true -> Necesario para que no se auto dropee de manera normal
allow-silk: false -> (Solo aplica a "_stages_") Mientras sea "false" el estado al ser roto con silktouch no se dropeara lo que si pasa de manera default en ItemsAdder

### Config al interior de Bloques:

**_MOVED TO plants.yml_**

Ejemplo:

![image](https://user-images.githubusercontent.com/102335860/180450996-d1dc0aae-a3bc-41e1-8d34-557fa7b0c847.png)

gold: <- es usado para identificar la posible planta de "oro" en la que se puede convertir

gold-percent: <- la probabilidad de 0 a 10 de convertirse en su variante de oro
©️ Idea obtenida de Origin Realms