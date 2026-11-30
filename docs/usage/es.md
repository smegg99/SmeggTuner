# SmeggTuner: Guía de uso

SmeggTuner 1.4.9

[Guía de uso (smeggtuner.com)](https://smeggtuner.com/es/docs/)

1. [primer uso](#primer-uso)
2. [La pantalla de sintonización](#la-pantalla-de-sintonización)
3. [Cada botón de la barra de herramientas](#cada-botón-de-la-barra-de-herramientas)
4. [Ajustes](#ajustes)
5. [Generador de señal](#generador-de-señal)
6. [Grabaciones WAV](#grabaciones-wav)
7. [Calibración de la tarjeta de sonido](#calibración-de-la-tarjeta-de-sonido)
8. [Teclado y ventanas pequeñas.](#teclado-y-ventanas-pequeñas)
9. [Si no aparece nada](#si-no-aparece-nada)

Pase el cursor sobre un botón y espere un momento para ver qué hace. No es necesario hacer clic. Haga clic en una imagen para ampliarla. Se selecciona un botón de color; un botón pálido no está disponible en el modo actual.

Esta guía y sus imágenes están disponibles sin conexión a través de **Ayuda** o Acerca de → Cómo usar SmeggTuner. Acerca de → La política de privacidad explica cómo la aplicación maneja sus datos, también sin conexión a Internet.

En Android, permita el acceso al micrófono cuando se le solicite. Aún puedes analizar un archivo WAV si te niegas. La captura de audio se detiene cuando sales de la aplicación. En un teléfono, el sintonizador muestra un gráfico a la vez: las pestañas encima cambian entre Entrada, Notas y Espectro. El volumen de salida está allí en **Ajustes**, y **Ayuda** y **Acerca de** son habitaciones propias al lado de **Afinar** y **Ajustes**. Las configuraciones exclusivas del escritorio, como la bandeja del sistema, no se aplican en Android.

## primer uso

1. [Descargar e instalar](https://smeggtuner.com/es/#downloads) → Abra **SmeggTuner** desde el menú de aplicaciones.
2. Conecte su micrófono → abra el menú del micrófono → selecciónelo.
3. Para un primer intento, elija un registro de una sola lengüeta en el acordeón. Deje **Auto**, **Nota individual** y **Lengüetas** 1 seleccionados.
4. Haga clic en el triángulo verde **Iniciar la medición con el micrófono**. Si se le solicita: **Calibrar ahora** → espere aproximadamente un minuto → **Volver** → **Iniciar la medición con el micrófono** nuevamente.
5. Permanezca en silencio durante los primeros segundos → toque una nota de manera constante → lea el número en **Lengüeta 1**. Una lectura negativa significa que el billete está plano. Una lectura positiva significa que la nota es aguda. Cero significa que la nota está afinada.
6. Haga clic en el cuadrado **Detener** cuando haya terminado.

Las cañas del trémolo están deliberadamente desplazadas. No es necesario que todos lean cero.

## La pantalla de sintonización

Este ejemplo tiene las tres lengüetas de acordeón seleccionadas, por lo que todas las tarjetas de resultados son visibles.

[![Todas las tarjetas en la pantalla de sintonización, marcadas de la A a la G](../../assets/screenshots/usage-es.png)](../../assets/screenshots/usage-es.png)

| tarjeta | Lo que muestra o hace |
|---|---|
| A - Entrada | El sonido llega al micrófono. Su encabezado muestra el nivel de entrada mientras se ejecuta. **Señal demasiado fuerte** significa que el sonido está sobrecargando la entrada; aléjese o baje el nivel de entrada. |
| B - Notas | El rango de notas. Haga clic en una nota para elegirla manualmente. Mantener presionado el mouse también reproduce esa nota a menos que la salida esté silenciada; movimientos de arrastre entre notas. **Auto** vuelve a la detección automática. En el modo Acordes, al hacer clic se reproduce una nota pero no se fija. |
| C - Espectro | Las frecuencias en el sonido. Los picos te ayudan a ver las cañas y sus matices. Esta es una pantalla, no un botón. |
| D - Nota y A4 | El nombre de la nota, la frecuencia en Hz y el estado. **Estable** aparece cuando el sintonizador tiene una lectura constante. Haga clic en el número **A4**, escriba el paso de referencia y presione **Enter**. El rango es 430-450 Hz; **Esc** cancela la edición. Déjalo en 440 a menos que necesites otra referencia. |
| E - Escala de desviación | Muestra qué tan lejos está el sonido del tono seleccionado: la izquierda es más baja, la derecha es más alta, el centro es cero. |
| F - Lengüeta 1 / Lengüeta 2 / Lengüeta 3 | Cada carta muestra la desviación de esa caña. Un resultado en blanco o **no detectada** no es cero. Las octavas y los acordes cambian los sonidos que representan estas tarjetas. |
| F - Batir 1 a 2 | La velocidad del ritmo entre la primera y la segunda caña. |
| F - Batir 2 a 3 | La velocidad del ritmo entre la segunda y tercera lengüeta. |
| G - barra inferior | Nombre de la aplicación, versión, mensajes, **Ayuda** y **Acerca de**. Un mensaje de error aquí explica una acción que falló. |

En una ventana pequeña, Entrada/Notas/Espectro se convierten en pestañas. El botón de controles de ajuste abre los controles adicionales de la barra de herramientas. Los botones izquierda/derecha al lado de las tarjetas de resultados muestran los demás resultados cuando no todos encajan.

## Cada botón de la barra de herramientas

[![Barra de herramientas ampliada con cada control numerado del 1 al 22](../../assets/screenshots/usage-toolbar-es.png)](../../assets/screenshots/usage-toolbar-es.png)

| No. | Botón o control | que hacer |
|---|---|---|
| 1 | Iniciar la medición con el micrófono / Detener | Triángulo verde: escucha el micrófono. Cuadrado: deja de escuchar. Para un archivo WAV, use su propio botón Reproducir. |
| 2 | Menú micrófono/archivo | Elija **Micrófono predeterminado del sistema**, un micrófono con nombre o **Analizar grabación…** para abrir un archivo WAV. **Actualizar la lista de dispositivos** busca un micrófono recién conectado. Deténgase primero para cambiar la entrada. |
| 3 | Reloj / calibración | Abra la calibración de la tarjeta de sonido. Este recordatorio aparece cuando falta una calibración, no es confiable o se está ejecutando. También puede abrir la calibración desde Configuración. |
| 4 | Auto | Deja que la aplicación elija la nota que estás tocando. |
| 5 | Flecha izquierda | Con una nota fijada, elige la siguiente nota inferior. |
| 6 | Nombre de la nota | Haga clic para fijar la nota actual. Haga clic nuevamente o use **Auto** para liberarlo. |
| 7 | Flecha derecha | Con una nota fijada, elige la siguiente nota más alta. |
| 8 | Nota individual | Mide una nota con hasta tres cañas que suenan juntas. |
| 9 | Octavas | Mide una nota junto con sus octavas superiores. |
| 10 | Acordes | Mide un acorde de tres notas. Los botones de fijación de notas y selección de lengüeta están deshabilitados aquí. |
| 11 | Cañas 1 | Incluye la primera caña. En Octavas, esta es la nota base y permanece. |
| 12 | Cañas 2 | Incluye la segunda caña. En Octavas, incluye la nota una octava más alta. |
| 13 | Cañas 3 | Incluye la tercera caña. En Octavas, incluya la nota dos octavas más arriba. Al menos una caña debe permanecer seleccionada en Nota única. |
| 14 | altavoz | Silencia o activa el sonido de la aplicación: tonos de referencia y reproducción WAV. Esto no silencia el micrófono. |
| 15 | control deslizante de volumen | Cambie el volumen con el que reproduce el sonido la aplicación. Pase el cursor para ver el porcentaje. Primero active el silencio si el control deslizante está desactivado. |
| 16 | Símbolo de onda | Abra o cierre el generador de señales que se describe a continuación. |
| 17 | Copo de nieve | Mantenga cada lectura estable hasta que termine la nota. Haga clic nuevamente para desactivar esto. |
| 18 | oreja | Conozca nuevamente el ruido de fondo de la habitación. Quédese en silencio durante unos cuatro segundos. Disponible mientras el micrófono está funcionando y aún no está aprendiendo. |
| 19 | Afinar | Regrese a la pantalla de sintonización. |
| 20 | Ajustes | Abra la configuración que se describe a continuación. |
| 21 | Ayuda | Muestra las instrucciones integradas y los atajos de teclado. Cerrar con **X**. |
| 22 | Acerca de | Muestra la versión, guía de uso sin conexión, política de privacidad y licencia. Utilice el enlace de correo electrónico para ponerse en contacto con el soporte técnico o con Ko-fi para hacer una donación. Cerrar con **X**. |

## Ajustes

Los cambios se guardan automáticamente. Haga clic en **Afinar** para regresar.

[![Los cuatro grupos de ajustes ampliados: micrófono, detección, lecturas y apariencia.](../../assets/screenshots/usage-settings-es.png)](../../assets/screenshots/usage-settings-es.png)

| grupo | controlar | Significado |
|---|---|---|
| A - Micrófono | Dispositivo de entrada + flecha de actualización | Elige el micrófono; actualice la lista después de conectar uno. Deje de sintonizar antes de cambiarlo. |
| A | Zumbido de red: Ninguno / 50 Hz / 60 Hz | Deje **Ninguno** a menos que escuche un zumbido de red. Elija la frecuencia adecuada para filtrarla. Deje de sintonizar antes de cambiar esto. |
| A | Calibración de la tarjeta de sonido: Abrir | Muestra la pantalla de calibración sin iniciar una medición. |
| A | Calibrar / Cancelar | Inicie la calibración o cancele una que se esté ejecutando. El texto cercano muestra su estado. |
| A | Volumen de entrada automático | Deje que la aplicación ajuste el nivel del micrófono mientras mide, si el dispositivo lo admite. |
| B - Detección | Rápida / Equilibrada / Estable | **Rápida** sigue los cambios rápidamente pero puede elegir la nota incorrecta. **Equilibrada** es una configuración intermedia. **Estable** cambia las notas más lentamente. |
| B | Transponer: menos / más | Establezca cuántos semitonos suena el instrumento por encima de sus nombres de notas, de 0 a 11. Se utiliza en el modo de nota única. Deje 0 para un instrumento sin transponer. |
| B | Lectura continua de la nota seleccionada | Muestra actualizaciones antes de que se bloquee la nota elegida manualmente. |
| B | Bloquear la frecuencia del la4 | Evite cambios en el campo A4 en la pantalla de sintonización. |
| C - Mediciones | Tolerancias: Caña / Beat | Escriba cuánta desviación acepta. Números más pequeños significan un juicio más estricto. Estas configuraciones no cambian el sonido. |
| C | Unidad de desviación: Unidades/Céntimos | Elija cómo se muestra la desviación de la caña. Una unidad es el 0,06% de la frecuencia de la nota; un centavo es una centésima de semitono. |
| C | Unidad de los batidos | Elija **Hz** para leer la frecuencia del latido en hercios. El otro botón muestra la unidad seleccionada para la desviación de lengüeta. |
| C | Nombres de las notas | Elija nombres internacionales B, alemán **H**, Do Re Mi o polaco C Cis D... H. |
| D - Aspecto | Tema: Sistema / Luz / Oscuridad | Siga el tema del escritorio o elija una pantalla clara u oscura. |
| D | Acento: Escritorio / Personalizado | Sigue el color del escritorio o elige el tuyo propio. En **Personalizado**, haga clic en el cuadrado de color para abrir el selector. Elija un color → **Aceptar**. **Cancelar** o **X** descartan la elección. |
| D | selector de color | Haga clic en un cuadrado preestablecido, escriba un código de color en #rrggbb o arrastre **Matiz** (color), **Saturación** (intensidad del color) y **Valor** (brillo). El cuadrado de vista previa muestra su elección. **Aceptar** lo aplica; Cancelar / X lo descarta. |
| D | Idioma | Elija el idioma de visualización de la lista. |
| D | Minimizar en la bandeja del sistema al cerrar | Al cerrar la ventana, la aplicación se ejecuta junto al reloj del escritorio. Haga clic en el icono de su bandeja para ocultarlo/mostrarlo; el menú de la bandeja tiene **Mostrar** y **Salir**. |

## Generador de señal

Haga clic en el botón 16 de la barra de herramientas para abrirlo. Reproduce un sonido de referencia para comparar de oído. Haga clic en 16 nuevamente para regresar a las lecturas.

[![Generador de señales con sus seis grupos de controles marcados](../../assets/screenshots/usage-signal-es.png)](../../assets/screenshots/usage-signal-es.png)

| No. | controlar | que hace |
|---|---|---|
| 1 | Flechas izquierda/derecha y nota | Elija una nota más baja o más alta. La nota y las frecuencias debajo muestran lo que se reproducirá. El encabezado muestra la referencia A4. |
| 2 | Menos / número / más | Establezca el desplazamiento de cada tono en centésimas. Menos lo reduce en un centavo; además lo eleva. También puede escribir el número y presionar Enter. Rango: -100 a +100. **Esc** cancela la escritura. |
| 3 | X al lado de un tono | Quita ese tono. El último tono no se puede eliminar. |
| 4 | Añadir un sonido | Añade otro sonido, hasta cuatro juntos. Cada uno obtiene su propia compensación. |
| 5 | Sinusoidal / Timbre de lengüeta | **Sinusoidal** reproduce un tono puro. **Timbre de lengüeta** agrega matices para imitar una caña. |
| 6 | Reproducir / Detener | Inicia o detiene el sonido de referencia. Sin ninguna nota elegida, Play espera la primera nota detectada. Mientras suena el tono, la medición del micrófono se detiene. |

El altavoz superior y el control deslizante de volumen también controlan este sonido. La tarjeta **Entrada** permanece encima del generador.

## Grabaciones WAV

Menú de micrófono 2 → **Analizar grabación…** → seleccione un archivo WAV → **Abrir**. **Cancelar** deja la entrada actual sin cambios. La tarjeta de archivo reemplaza a **Entrada**.

[![Botones de reproducción WAV y forma de onda con controles numerados.](../../assets/screenshots/usage-file-es.png)](../../assets/screenshots/usage-file-es.png)

| No. | controlar | que hace |
|---|---|---|
| 1 | Reproducir / Pausa | Reproduzca y mida la grabación; pausar en la posición actual. |
| 2 | Detener | Deténgase y regrese al inicio de la parte seleccionada. |
| 3 | Saltar para empezar | Salta al inicio de la parte seleccionada. |
| 4 | Saltar al final | Salta hasta su final. |
| 5 | Bucle | Repita la parte seleccionada o todo el archivo si no hay nada seleccionado. |
| 6 | Lupa menos | Aléjese para ver más de la grabación. |
| 7 | lupa plus | Haz zoom para ver una parte más pequeña en detalle. |
| 8 | Expandir flechas | Muestra la grabación completa. |
| 9 | Borrar selección | Seleccione toda la grabación nuevamente. |
| A | Forma de onda y línea de tiempo. | Haga clic para mover la posición de reproducción. Arrastre por la forma de onda para seleccionar una parte. Arrastra el cursor de reproducción o la línea de tiempo para moverte por el sonido. La rueda del ratón hace zoom; Shift + rueda mueve la vista hacia los lados. |
| B | Tira de visión inferior | Haga clic o arrastre para mover la ventana visible a través de la grabación. |
| - | Nombre de archivo y contador de tiempo | El encabezado muestra el nombre del archivo, la posición actual y la duración total. |

Utilice el altavoz superior y el control deslizante de volumen para reproducir sonido. En una ventana pequeña, los controles adicionales del archivo se encuentran debajo del botón de controles de ajuste. Para volver a la sintonización en vivo: detenga la reproducción → menú de micrófono → elija su micrófono → **Iniciar la medición con el micrófono**.

## Calibración de la tarjeta de sonido

Abra el botón del reloj 3, o Configuración → Calibración de la tarjeta de sonido → Abrir. Corrige la sincronización de la tarjeta de sonido, por separado para cada micrófono. No es necesario tocar ninguna nota.

[![Etapas de calibración, estado, medidas y botones de acción.](../../assets/screenshots/usage-calibration-es.png)](../../assets/screenshots/usage-calibration-es.png)

| No. | Área o control | lo que significa |
|---|---|---|
| 1 | Calentar → Medir → Listo | La etapa actual. Aparece un indicador de progreso mientras se mide. |
| 2 | Estado y resultado | Indica si la calibración falta, se está ejecutando, es exitosa o no es confiable. Siga el mensaje si le pide que vuelva a intentarlo. |
| 3 | Figuras del reloj y gráfico. | Desplazamiento del reloj: error de sincronización medido. Estabilidad: cuánto varía. Frecuencia de muestreo: muestras de audio por segundo. Transcurrido: tiempo transcurrido. Abandonos: faltan bloques de audio. Estas son lecturas, no configuraciones. |
| 4 | Volver / Cancelar | Volver a la pantalla anterior; Durante la medición, este botón cancela la calibración. |
| 5 | Calibrar / Volver a calibrar | Inicie una medición o repítala. Espere hasta que termine, generalmente alrededor de un minuto. |

En el primer inicio, se abre **Calibrar ahora** e inicia este proceso. **Continuar sin corrección** comienza a sintonizar sin esa corrección. Después de la calibración, regrese a Tune y presione Iniciar.

## Teclado y ventanas pequeñas.

| donde | llaves | acción |
|---|---|---|
| Pantallas principales | 1 / 2 | Sintonización / Configuración. Estas teclas no seleccionan recuentos de lengüetas. |
| Sintonizador | A | Cambia la selección de notas automática/manual. |
| nota fijada | Izquierda/Derecha o coma/punto | Nota anterior/siguiente. |
| Sintonizador | **H**; **Space** con entrada de micrófono | Alternar retención. |
| Generador de señal | **Space**; Izquierda/Derecha; Abajo / Arriba | Reproducir/detener; cambiar un semitono; cambiar una octava. |
| archivo WAV | **Space**, **Home** / **End**, **L**, **M** | Reproducir/pausar, inicio/fin seleccionado, bucle, silencio. |
| archivo WAV | +/-, **F**, **S** | Acercar/alejar, ajustar todo el archivo, ajustar la parte seleccionada. |

Los atajos no se activan mientras escribe en un campo o utiliza un cuadro de diálogo abierto. En una ventana pequeña, use las pestañas Entrada / Notas / Espectro, el menú de controles adicionales de la barra de herramientas y las flechas al lado de las tarjetas de resultados.

## Si no aparece nada

Detener → comprobar el micrófono → Iniciar. Manténgase en silencio mientras la aplicación detecta el ruido de la habitación y luego mantenga presionada una nota de manera constante. **Demasiado bajo** significa que no puede escuchar suficiente sonido. **Señal poco fiable** significa que la entrada no es confiable. Un control gris suele estar disponible después de detenerse, cambiar de modo o seleccionar una nota; Pase el cursor sobre él para conocer el motivo.

Si se abre una ventana de informe de errores, el mensaje y los detalles describen la falla. Sus botones disponibles son:

| Botón | acción |
|---|---|
| Copiar informe / Guardar informe | Copie el informe o guárdelo en un archivo. |
| Informe por correo electrónico/Mostrar archivo de registro | Abra su aplicación de correo electrónico con el informe o abra el archivo de registro. |
| Esperar/Cerrar e informar | Dale más tiempo a una aplicación que no responde o ciérrala y prepara su informe. |
| Cerrar / Reiniciar | Cierra la ventana del informe o intenta iniciar la aplicación nuevamente. |
