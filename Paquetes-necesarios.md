**Estos paquetes son necesarios para el funcionamiento correcto de los shaders, tanto para editarlos como para visualizarlos en su totalidad.**

# **Descarga URP Unity**
Luego de la creación del proyecto con la versión instalada y de abrir el proyecto, se procede a descargar URP, el sistema de renderizado que permitirá la creación de los sombreadores.

1. Para poder descargar el sistema de renderizado, se debe ir a la pestaña de “Manejo de Paquetes” en la parte de “Ventana”

   ![image](https://github.com/Kiimby/Unity-URP-Shaders/assets/50971210/4522f869-2d49-4b3b-bba5-707d120d8ea3)

2. Se debe cambiar la opción de paquetes, de paquetes en proyecto, se debe seleccionar la opción “Unity Registry” que sería Registro de Unity

   ![image](https://github.com/Kiimby/Unity-URP-Shaders/assets/50971210/b7d744fc-4730-4d72-b375-24636ed986f6)

3. Luego de cambiar a paquetes del registro de unity, se procede a escribir en la caja de búsqueda el nombre del paquete, en este caso sería “Universal Render Pipeline”

4. Se selecciona la opción “Universal RP” y se da click en “Install”

   ![image](https://github.com/Kiimby/Unity-URP-Shaders/assets/50971210/a3447113-fcf4-483e-ac09-c83a2b0498b8)

# **Descarga Visual Effect**

Se usará Visual Effect Graph para la creación y el uso de un shader en específico por lo que se procede a descargar la herramienta por medio del instalador de paquetes, en el registro de Unity.

   ![image](https://github.com/Kiimby/Unity-URP-Shaders/assets/50971210/ad14da07-55bf-4fa2-9d6a-91d5eaf024e7)

# **Instalación URP**

Después de descargar URP del registro de paquetes, se procede a crear la herramienta de renderizado y a instalarla en los ajustes de Unity para poder utilizar la herramienta Shader Graph más adelante.

1. Se crea una carpeta en la que se guardará el archivo de URP, luego de crearse

   ![image](https://github.com/Kiimby/Unity-URP-Shaders/assets/50971210/e59c1904-2e7b-45e9-bee1-e22206b52d5e)

2. Dentro la carpeta, se realiza un click derecho donde se selecciona la opción “Create > Rendering y se procede a dar click a la opción denominada como URP Asset (With Universal Render)

   ![image](https://github.com/Kiimby/Unity-URP-Shaders/assets/50971210/57819c2f-db1e-4be0-a289-2acef697b1fb)

3. Luego de dar click para crear el asset y asignarle nombre, se crearán dos archivos, el primero es el objeto de Render y el segundo el que guarda los datos del Renderer, el asset de Render es que se instalará en los ajustes del proyecto, para ello se debe ir a “Edit > Project Settings > Graphics” donde se seleccionará el asset creado

   ![image](https://github.com/Kiimby/Unity-URP-Shaders/assets/50971210/405d4e3a-a893-4bc2-a342-ad9fc9f8c59a)

4. Dentro de la venta de “Ajustes de Proyecto”, es necesario entrar al ajuste de gráficos para situar el asset URP, luego de ello aparece una ventana donde se pregunta si se desean aplicar los cambios y se da en “Continue”

   ![image](https://github.com/Kiimby/Unity-URP-Shaders/assets/50971210/40bf3439-d303-48c3-957d-c1bdff7a7765)


