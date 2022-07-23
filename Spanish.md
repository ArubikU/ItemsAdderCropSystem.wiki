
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

## Loots
### Los loots de las plantas se pueden cambiar?
![image](https://user-images.githubusercontent.com/102335860/180451398-8529ddc1-9d8a-47c9-94db-8e9da65e6f06.png)

Como se puede apreciar en la imagen el loot es 100% manejado por ItemsAdder.
*El plugin auto dropea el loot al romper el farm block abajo del Estado*

## Semillas y Base
### Como crear la semilla para las plantas?

![image](https://user-images.githubusercontent.com/102335860/180451603-74a1ca97-d421-41c7-b3c4-0d358bef35d1.png)

Como podemos ver usa el "prefix" establecido anterior mente y luego el sufijo de "_seed" para establecer la semilla que al hacer click derecho en un farm block pondrá sobre el un bloque custom con id "namespace":"prefix"_stage_1
El item que solo usa el prefix de id tiene algo especial y es 2 configs extras

**_MOVED TO plants.yml_**

![image](https://user-images.githubusercontent.com/102335860/180451911-c076723f-1912-475d-a006-29ec41ae50fa.png)

El "extra-water" sirve para configurar si tomara mas o menos agua al crecer (es comparable al agua de config.yml ya que solo aumenta o resta no estable algo exacto)
El "stages-grow" sirve para configurar cuantos Estados crecerá al momento de que crezcan las plantas puede ser un numero exacto , negativo o en un ratio usando el formato <num1>~<num2>
El "light-level" sirve para configurar el nivel de luz minimo para que la planta cresca

# Funciones y Configuracion
## config.yml

![image](https://user-images.githubusercontent.com/102335860/180453184-e1e46844-a56e-4534-b42e-330d48aa4aee.png)

* time: Usado para deshabilitar el tiempo de crecimiento custom de las plantas
* no-fertilizer-msg: Se usa para remplazar <instance:fertilizer> si es que no hay ningun fertilizante (GENERIC)
* fertilizer.max: Establece el maximo de fertilizantes
* mythic-lib: habilitar o deshabilitar el uso de mythiclib en ciertas partes del complemento
* block-packets: Si enviar el cambio del bloque por packets o de una manera vanilla
* block-mode: Uso 100% para pruebas no tocar!
* max-water: El agua maxima de las instancias
* async-not-safe: Habilita metodos asyncronos (no es 100% seguro el funcionamiento)
* max-water-error: Mensaje enviado cuando se alcansa el agua maxima en una instancia (Soporta placeholder api , IacsPlaceholders, MiniMessage)
* water-identifier-msg: Es el mensaje enviado por el identificador al hacer click derecho a la instancia
* water-identifier: Es el id y namespace del identificador
* sprinkler: El bloque del rociador de agua
* bone-meal: true/false usado para habilitar o deshabilitar el bonemeal en plantas
* bone-meal-percent: 1 to 10 usado para la probabilidad de crecimiento con bonemeal
* farming_station: la con la que podras interactuar y convertirla a una instancia
* water_farming_station: la version humeda de la farming_station
* water-default: si habilitaras el uso default de WATER_BUCKET y WATER_POTION
* WATER_BUCKET: 1000 el agua que otorga el cubo de agua en la instancia
* WATER_BOTTLE: 250 el agua que otorga la botella de agua en la instancia
* items: -> Miralo en [config.items](https://github.com/ArubikU/ItemsAdderCropSystem/wiki/Spanish#configitems)
* worlds: Lista de mundos habilitados
* water-take: Cuanta agua toma despues del timer
* time-grow: (El tiempo en segundos del timer, con este crecen las plantas o se les quita tiempo restante para crecer)
* events: todo el sistema de eventos (similar a mythicmobs) -> Miralo en [config.events](https://github.com/ArubikU/ItemsAdderCropSystem/wiki/Spanish#configevents)

## config.items
 En la config de items puedes poner items del ItemsAdder para usarlos como rellendores de agua

![image](https://user-images.githubusercontent.com/102335860/180582561-85da2124-d2f7-47e9-bb0a-e8d7c294e957.png)

Como ven en el ejemplo hay varios tipos de funciones. Veámoslas

### toItem:
  Esta función es usada para pasar el item a un ItemCustom o Item de Minecraft Vanilla,
  contiene 1 parámetro propio cual es toItem que es usado para colocar la id del item si quieres que  
  sea vanilla debes colocarle de sufijo "MC:" si no le colocas ese sufijo exacto sera tomo como un
  item del ItemsAdder (No Soporta cantidades, ósea si tienes mas de 1 item igual se te establecera  
  el item de la mano a 1 sin importar la cantidad)

### reduceAmount:
  Esta función es similar a la toItem pero con el cambio de que si soporta las cantidades de objetos 
  y va consumiendo poco a poco.

### reduceUsages:
  Esta función sirve para remover los usos custom de un item del ItemsAdder, contiene 2 
  parámetros propios, cuales son: usages (usado para determinar cuantos usos quitara) y 
  remove que es para eliminar el item si los usos son menores / iguales a cero

### reduceDurability:
  Similar a la de arriba pero para la durabilidad custom
## config.events
Acá podemos ver eventos y sus posibles acciones, condiciones y placeholders

### Eventos disponibles:

* ~OnAddWater -> Invocado cuando un jugador llena una instancia
* ~OnTakeWater -> Invocado cuando el agua baja de nivel
* ~OnSprinklerFill ->  Invocado cuando una instancia no es vaciada por tener un rociador cerca
* ~BlockBreak ->  Invocado cuando un bloque custom es roto
* ~RightClick -> Invocado cuando un bloque custom recibe un click derecho
* ~LeftClick -> Invocado cuando un bloque custom recibe un click izquierdo
* ~LeftClickAir -> Invocado cuando golpeas al aire con click izquierdo
* ~RightClickAir -> Invocado cuando haces click derecho en el aire

### Acciones:

* particle:{} -> : { "offset_x","offset_y","offset_z","particle","amout","speed","delay" } Útil para poder hacer efectos con partículas
* sound:{} -> : {"sound","volume","pitch","delay"} Reproducir un sonido usar formato: ambient.underwater.enter
* actionbar,msg,system,tittle,subtittle :{} -> Sirve para enviar un "mensaje" del tipo de acción  (Usa MiniMessages Format) recuerda solo poner uno Ejemplo: msg:{message:"eres cool"} ~OnAddWater
* command:{} -> {"command"}  Enviar un comando vía consola

** inside var {"delay"} es usado en cualquier accion como un delay despues del evento **

### Condición: 
se usan dentro de la linea de evento para ejercerlo solo en cierto momento específicos.
* {shifting=true} -> Si el jugador no esta agachado/shifteando se cancelara
* {gamemode=CREATIVE} -> Se usara para veriricar el modo de juego que si no es el mismo es cancelado
* {VanillaBlock=DIRT} -> Para verificar si el bloque interactuado es un bloque vanilla
* {CustomBlock=croper:farm} ->  Para verificar si el bloque interactuado es un custom
* {MB>=10} -> Para verificar si la cantidad de agua de la instancia es menor que y si es mayor se cancela
* {MB<=10} -> Para verificar si la cantidad de agua de la instancia es mayor que y si es menor se cancela
* {MB_EQ=10} -> Para verificar si la cantidad de agua de la instancia es igual al numero y si no lo es se cancela
* {placeholder=%player_name%;placeholder-eq=notch} -> Sirve para comparar si un placeholder es igual a el output predefinido
* {involucred=<namespaceid OR material>} -> Si hay algun item involucrado y si es igual al item marcado
* {mainhand=<namespaceid OR material>} -> Si el item en mano es igual al item marcado

## Placeholders
Estos placeholders se pueden usar en los eventos o mensajes 

* cnf:"rute" -> Obtener una data de la config.yml
* player:displayname -> Si el evento involucra un jugador puedes obtener el nombre mostrado del jugador
* player:name -> Si el evento involucra un jugador puedes obtener  el nombre del jugador
* player:uuid -> Si el evento involucra un jugador puedes obtener  la uuid del jugador
* instance:mb -> Si el evento involucra un jugador puedes obtener  el agua de la instancia si esta involucrada
* instance:seed -> Obten la semilla de la instancia si esta involucrada
* instance:location -> Obten la locacion de la instancia si esta involucrado
* instance:fertilizer -> Obten el display name del fertilizante o su apartado en config.no-fertilizer-msg
* instance:fertilizer-amount -> Obten la cantidad de fertilizantes si este existe
* block:material -> Obten el material del bloque interactuado
* location:x -> cordenada x del evento
* location:y -> cordenada y del evento
* location:z -> cordenada z del evento
* location:world -> mundo del evento
* location:chunkx -> cordenada x del chunk
* location:chunkz -> cordenada z del chunk
* location:chunk_loaded -> El chunk esta cargado true/false