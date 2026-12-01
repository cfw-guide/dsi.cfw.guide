# Preguntas Frecuentes

## ¿Debería actualizar el sistema?

**No** se recomienda a instalar una actualización a menos que sepas que se han comprado DSiWare. Si bien es posible seguir esta guía si actualizas, el único beneficio real sería acceder a la tienda de Nintendo DSi para volver a descargar tus títulos comprados. Todos los demás beneficios, como la integración de Facebook a la aplicación Cámara Nintendo DSi, ya no son utilizables o suficientemente provechosos para justificar las desventajas:

- Instalando Actualizaciones de Sistema es conocido a **causar bloqueos** consolas, con el mismo frecuencia como cuando instalando Unlaunch
- Ya no podrás usar exploits antiguos, lo que es posible que necesites hacer si no puedes usar los exploits recomendados
- La compatibilidad con flashcards se ve reducida. Instalar Unlaunch previene que esto ocurra

La única excepción es si quieres instalar Unlaunch en una DSi con la versión 1.4.2 del sistema: ahora mismo no es compatible con el Safe Unlaunch Installer (por un fallo) y será necesario que actualices tu DSi a la versión 1.4.5.

## ¿Cuál es el mejor exploit?

Unlaunch suele ser la mejor opción. La única desventaja es que tiene un pequeño riesgo de bloqueo total al instalar. En general, se recomienda usar Memory Pit para instalar Unlaunch. Si quieres evitar riesgos, se recomienda usar Flipnote Lenny en su lugar, ya que tiene menos problemas con homebrew que Memory Pit mientras que es igual de seguro y fácil de desinstalar. Abo podrás ver una lista de ventajas y desventajas de cada exploit principal:

### Memory Pit

Ventajas:

- Rápido y fácil de usar
- No hay riesgo de dañar la consola, y desinstalar es tan simple como remover la tarjeta SD o eliminar un archivo
- Compatible con todas las consolas DSi a no ser que la cámara esté dañada y el tutorial de la aplicación Cámara DSi no se haya completado

Desventajas:

- Requiere iniciar la aplicación Cámara Nintendo DSi cada vez que quieras acceder a aplicaciones homebrew
- Incompativle con ciertos homebrew y títulos en modo DSi debido a que la WRAM sólo es accesible por la CPU ARM7
- Las aplicaciones homebrew no pueden acceder a la ranura Slot-1 (donde van los cartuchos de DS)
- El acceso al DSP está bloqueado, lo que resulta en peor calidad de audio en GBARunner2
- Las fotos en la tarjeta SD no se pueden ver en la aplicación Cámara Nintendo DSi mientras Memory Pit esté instalado, ya que por ahí se accede al exploit
  - La única forma de acceder a las fotos en la tarjeta de SD mientras Memory Pit esté instalado, es a iniciar una volcada de ROM de la aplicación de DSi Camera usando nds-bootstrap (v0.61.3 or posterior) a través de **TW**i**L**ight Menu++

### stylehax

Ventajas:

- Mejor compatibilidad con títulos en modo DSi y Homebrew, en comparación con Memory Pit
- Fácil de usar
- No existe riesgo de averiar la consola
- Utilizable en las consolas que tengan la cámara averiada
- Mejor sonido en GBARunner2

Desventajas:

- Requiere acceso a internet
- Requiere cargar la aplicación Nintendo DSi Browser cada vez que quieras acceder a aplicaciones homebrew, lo cual es un poco más lento que usar Memory Pit
- Las aplicaciones homebrew no pueden acceder a la ranura Slot-1 (donde van los cartuchos de DS)

### Flipnote Lenny

Ventajas:

- Mejor compatibilidad con títulos en modo DSi y Homebrew, en comparación con Memory Pit
- No hay riesgo de dañar la consola, y desinstalar es tan simple como remover la tarjeta SD o eliminar una carpeta
- Utilizable en las consolas que tengan la cámara averiada
- Mejor sonido en GBARunner2

Desventajas:

- Requiere cargar Flipnote Studio cada vez que quieras acceder a aplicaciones homebrew, lo cual es un poco más lento que usar Memory Pit
- Las aplicaciones homebrew no pueden acceder a la ranura Slot-1 (donde van los cartuchos de DS)

### Unlaunch

Ventajas:

- Permite cargar homebrew y títulos DSiWare inmediatamente al encender la consola, con comandos de acceso rápido opcionales
- Acceso completo a las funciones del sistema sin ninguna restricción, lo que permite:
  - Acceder a la ranura Slot-1, permitiéndote volcar roms de cartuchos de juego y cargar flashcards incompatibles
  - Mejor sonido en GBARunner2
- Remueve el bloqueo regional en cartuchos de juego con mejoras DSi o exlcusivos para DSi
- Protección ante la mayoría de formas de ocasionar un bloqueo total
- Se pueden ejectuar juegos con mejoras DSi en modo DSi sin necesidad de una ROM donante
- Pueden ejecutarse aplicaciones homebrew antiguas a través de nds-bootstrap-hb

Desventajas:

- Muy pequeño riesgo de **bloquear** la consola cuando instalando
- Luego, un poco más alto, riesgo de bloquearlo si decides a [desintsalarlo](uninstalling-unlaunch.html)
- No es compatible con consolas de desarrollo

## ¿Perderé funcionalidades si modifico mi consola?

Si instalas Unlaunch o Flipnote Lenny, no se perderá ninguna funcionalidad. Si usas MemoryPit, no podrás ver las fotos en la tarjeta SD usando la Cámara DSi , a menos que inicies una ROM volcada de aplicación Cámara DSi usando nds-bootstrap a través de **TW**i**L**ight Menu++ .

- Para recuperar la habilidad a ver las fotos de tu tarjeta SD cuando iniciando la Cámara DSi del menú DSi, instala Unlaunch o cambiar a un exploit diferente, entonces elimina el archivo `pit.bin` de Memory Pit
  - Si `tip.bin` existe en la misma carpeta, renómbrarlo a `pit.bin`

## ¿Cómo juego a ROMs volcadas de cartuchos de Nintendo DS?

Jugar ROMs volcadas en la consola requiere el uso de una flashcart o de nds-bootstrap, un programa que permite cargar juegos desde la tarjeta SD redirigiendo hacia esta las instrucciones de lectura/escritura originalmente dirigidas a la ranura Slot-1 de la consola.

- Con TWiLight Menu++ y AKMenu-Next puedes navegar por tu tarjeta SD para buscar ROMs que puedas ejecutar con nds-bootstrap. Las ventajas de usar estos menús son: tener un menú de trucos, configuraciones separadas para cada juego y evitar las restricciones que conlleva utilizar redireccionadores. En otras palabras, puedes colocar ROMs directamente en tu tarjeta SD y jugar sin más configuraciones. No hay límite de 39 juegos por pantalla, no se requieren hiyaFCW o Unlaunch, y no hay restricciones en cuanto al tamaño disponible en la tarjeta SD
- Los usuarios de hiyaCFW pueden crear redireccionadores para el menú DSi de la SDNAND usando la guía para [Redireccionadores para juegos de DS](https://wiki.ds-homebrew.com/ds-index/forwarders?tab=tab-dsi-sd-card) en la wiki de DS-Homebrew, pero esto tiene algunas limitaciones. Sólo se pueden tener 39 títulos en pantalla, y es menos conveniente hacerlos que usar TWiLight Menu++
  - Si no tienes instalado hiyaCFW y te gustaría usar redireccionadores, puedes seguir la [guía de instalación de hiyaCFW](https://wiki.ds-homebrew.com/hiyacfw/installing) en la wiki de DS-Homebrew.

## ¿Como actualizo mis aplicaciones homebrew?

- **Unlaunch** - Sigue las instrucciones de la página [Instalando Unlaunch](installing-unlaunch.html)
  - **NO ES NECESARIO** desinstalar Unlaunch primero
- **hiyaCFW** - Reemplaza el archivo `hiya.dsi` de la raíz de la tarjeta SD con la [versión más actualizada](https://github.com/RocketRobz/hiyaCFW/releases).
- **TWiLight Menu++** - Sigue las instrucciones de la [wiki de DS-Homebrew](https://wiki.ds-homebrew.com/twilightmenu/updating-dsi)
- **AKMenu-Next** - Sigue las instrucciones de la [documentación de AKMenu-Next](https://coderkei.github.io/akmenu-next-docs/guides/akmenu-next/#__tabbed_1_5)
- **nds-bootstrap** - Copia los archivos `nds-bootstrap-hb-release.nds` y `nds-bootstrap-release.nds` a la carpeta `_nds` en la raíz de tu tarjeta SD
  - Si usas TWiLight Menu++, es muy probable que la última versión de nds-bootstrap esté incluida en TWiLight Menu++
- **GodMode9i, dumpTool, Forwarder3-DS, etcétera** - Sigue las instrucciones usadas para descargarlos

Otras aplicaciones homebrew pueden usar otros métodos para actualizar.

## Soy nuevo o me gustaría rehacer mi configuración. ¿Por dónde empiezo?

- Si todavía no has modificado tu consola o quieres actualizar Unlaunch en tu sistema, recomendamos empezar por el inicio de esta guía y continuar con las páginas siguientes. Asegúrate de leer todo en la página de inicio
- Si tienes la versión más reciente de Unlaunch, sigue la [guía de instalación de TWiLight Menu++](https://wiki.ds-homebrew.com/twilightmenu/installing-dsi) para instalar TWiLight Menu++ en tu sistema

## ¿Cómo elimino el control parental?

- El [generador de mkey](https://mkey.nintendohomebrew.com) puede generar el código que necesitas para eliminar el control parental

## ¿Puedo cambiar la región de mi consola?

Sí, hay distintos métodos para hacerlo, dependiendo de lo que quieras cambiar:

- El método más simple y seguro es instalar TWiLight Menu++, te permite usar cualquier lenguaje oficial y aún más sin requerir modificaciones de la NAND
- Si quieres cambiar la región del sistema y estás usando hiyaCFW, abre el menú de configuración y cambia la configuración de región (no es posible con NANDs de las regiones de China y Corea)
  - Si al hacerlo deja de funcionar la pantalla táctil, vuelve a poner el valor original de la región y, en su lugar, utiliza el parcheador [hiyalang](https://github.com/Yoti/cli_hiyalang/releases) de Yoti en consolas DSi asiáticas. Para consolas DSi americanas, puedes utilizar [esta versión de hiyalang](https://github.com/Simonsator/cli_hiyalang/releases/).
- Por último, si quieres cambiar la región en la propia NAND del sistema, puedes utilizar [DSi Language Patcher](https://gbatemp.net/threads/release-dsi-language-patcher.582836/) de Mighty Max.

## ¿Qué pasó con Lazy DSi Downloader? ¿Cómo instalo homebrew sin usarlo?

Lazy DSi Downloader era un programa que, esencialmente, te permitía saltar el proceso de instalación manual, ya que descargaba e instalaba los archivos necesarios en tu tarjeta SD. Sin embargo, por como fue programado y distribuido, muchos usuarios encontraban problemas varios y terminaban teniendo que instalar homebrew de forma manual, ya que eras más rápido y/o sencillo que resolver lo que fuese que estuviese causando el problema.

Hemos dejado de recomendar el uso de Lazy DSi Downloader para evitar que otros usuarios tengan estos problemas y ahora recomendamos [la instalación manual](get-started.html).

- Si llegaste a esta página por un tercero que recomendaba usar Lazy DSi Downloader, las instrucciones que estabas siguiendo estaban desactualizadas. Por favor, usa esta guía, ya que es mantenida constantemente por los desarrolladores de estos proyectos.

## ¿Qué tipo de tarjeta SD debería usar?

- Deberías comprar una tarjeta SD de una marca confiable
- Funcionarán tanto una tarjeta SD de tamaño normal como una tarjeta micro SD con un adaptador
- Cualquier capacidad de entre 1 GB y 2 TB funcionarán. 8 GB suele ser suficiente para el uso general
  - Algunas aplicaciones, como hiyaCFW, pueden ver tiempos de carga prolongados según la capacidad de la tarjeta utilizada
- Se recomienda el uso de tarjetas de velocidad clase 8 o superior
- Lee la [guía de tarjetas MicroSD falsificadas](https://www.flashcarts.net/microsd-fakes) para confirmar que no vas a comprar una tarjeta SD o MicroSD falsa.
- Not all SD card brands are compatible with the DSi, particularly certain budget brands, as they do not appear to work properly with the DSi, so please ensure you get a brand [not listed in this page.](https://www.flashcarts.net/microsd-compatibility)

## ¿Puedo usar la tarjeta SD de mi consola en otros sistemas?

Usualmente, sí, con un par de excepciones:

- hiyaCFW solo funcionará en el sistema para el que se configuró
- Incluso si usas nds-bootstrap o una flashcard, los códigos de amigo en juegos en línea se resetearán cuando se intente entrar en línea usando una consola diferente

## ¿Puedo cambiar de tarjeta SD después de que ya esté todo listo y configurado?

Formatea tu nueva tarjeta SD siguiendo las instrucciones de [Preparación de la tarjeta SD](sd-card-setup.html) y luego simplemente mueve tus archivos de tu tarjeta antigua a la nueva.

## ¿Puedo usar mi consola normalmente sin introducir la tarjeta SD después de instalar homebrew?

Sí. Si no instalaste Unlaunch, tu consola permanecerá con el sistema intacto. _Si desinstalaste Unlaunch_, tal vez debas [configurarlo](installing-unlaunch.html#section-iii-post-unlaunch-configuration) para que se cargue automáticamente el menú de DSi original en casos concretos.

## La [página de Unlaunch](https://problemkaputt.de/unlaunch.htm) indica que se desconoce si la versión 2.0 es segura. ¿Debería usar una versión anterior?

La página de Unlaunch no ha sido actualizada desde que se publicó la versión 2.0, en 2019. La gran mayoría de usuarios no han experimentado problemas usando esta versión, así que puede considerarse segura.

## ¿Cómo puedo jugar títulos DSi volcados?

La forma recomendado es iniciarlos usando TWiLight Meni++, debido a su métedo simple para añadir juegos al menú, y que no hay un límite arbitrario de cuántos títulos puedes instalar. Si el método de ejecución de DSiWare es nds-bootstrap, además, ganas el beneficio de poder hacer capturas de pantalla y usar trucos, junto con cualquier otra ventaja proporcionada por el menú dentro del juego.

Sin embargo, para los pocos títulos incompatibles, puedes usar [NTM](https://github.com/Epicpkmn11/NTM/releases) para instalarlos, o bien en la memoria interna o en la [SDNAND de hiyaCFW](https://wiki.ds-homebrew.com/hiyacfw/installing). Además de carecer de los beneficios previamente mencionados, también hay un límite de 39 títulos, y no se pueden exceder 128Mib/1024 bloques en tamaño. Para la memoria interna, también hay un pequeño riesgo de bloqueo total del sistema al escribir al almacenamiento interno.
