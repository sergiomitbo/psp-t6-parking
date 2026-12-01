# Tarea · Parking público · Semáforos, synchronized y monitores

PSP · Tema 6 · 2.º A DAM · 2026/2027 · Nombre y apellidos: Sergio Mitchell Bocero

## Estado de la tarea

| Nivel | Clase | Qué hay que hacer | Hecho |
|---|---|---|---|
| 1 | `Nivel1SinControl` | Ejecutar y observar (no se cambia el código) | ☑ |
| 2 | `Nivel2Synchronized` | TODO 2a-2c | ☑ |
| 3 | `Nivel3Semaforos` | TODO 3a-3g | ☑ |
| 4 | `Nivel4Monitor` | TODO 4a-4c | ☑ |

Cada nivel 2, 3 y 4 lo he ejecutado 20 veces seguidas y ha salido todo OK en todas (0 ERROR).

**Qué he hecho en cada nivel**

- **Nivel 2:** `entrar()`, `salir()` y los tres getters son `synchronized`. No he quitado los `Util.dormir()`.
- **Nivel 3:** `plazas = new Semaphore(PLAZAS, true)` y `cajero = new Semaphore(1)`. Los coches normales usan `acquire()` y el impaciente `tryAcquire(400, TimeUnit.MILLISECONDS)`. Justo después de conseguir la plaza empieza un `try` y la plaza se devuelve con `release()` en el `finally`. El cajero también va con `acquire()` y `release()` en su propio `finally`. Los tres métodos de `Caja` son `synchronized`.
- **Nivel 4:** todos los métodos del parking son `synchronized`. En `entrar()` hay un `while (libres == 0) { log; wait(); }` y en `salir()` un `notifyAll()`. No hay semáforos.

## Capturas

Salida de una ejecución de cada nivel (el bloque «CIERRE DEL NIVEL» está al final).

**Nivel 2 · synchronized**

![Nivel 2 en OK](capturas/nivel2.png)

**Nivel 3 · Semáforos**

![Nivel 3 en OK](capturas/nivel3.png)

**Nivel 4 · Monitor**

![Nivel 4 en OK](capturas/nivel4.png)

## Respuestas a «Para pensar»

Todas las pruebas las he hecho en una copia del proyecto. El código que entrego es el correcto.

### Nivel 1

**1. Quita `Util.dormir(5);` de `entrar()` y ejecuta diez veces. ¿Sigue fallando siempre? ¿Significa eso que el programa ya es correcto?**

No falla siempre. En mis 10 ejecuciones la comprobación de las plazas salió OK las 10 veces (aparcaron 3 coches, máximo 3/3), porque sin la pausa el `if` y el `libres--` van tan seguidos que es muy difícil que otro hilo se cuele entre medias. Pero la caja falló en 2 de las 10 (recaudado 4 € en vez de 6 €), porque `salir()` sigue sin proteger. Y aunque hubieran salido las 10 bien, el programa no sería correcto: la condición de carrera sigue ahí, solo pasa menos veces. Con otra máquina, más carga o más coches puede volver a aparecer.

**2. Si cambias `libres--` por `libres = libres - 1`, ¿se arregla algo? ¿Por qué?**

No se arregla nada. En 5 ejecuciones salió igual que el original: entraron los 8 coches (máximo 8/3) y la caja daba entre 8 y 14 € en vez de 16 €. `libres--` y `libres = libres - 1` son lo mismo: leer, restar y escribir, tres pasos que no son atómicos. Además, el problema principal no está en la resta, sino en que mirar (`if (libres > 0)`) y actuar van separados.

### Nivel 2

**3. `entrar()` devuelve las plazas que quedan en vez de que el coche las lea después con `getLibres()`. ¿Qué podría pasar si las leyera después?**

Que leería un valor que ya no es el suyo, porque entre que sale de `entrar()` y llama a `getLibres()` otro coche puede haber entrado. Lo probé haciendo que el coche tarde 6 ms en mirar el panel: Coche-1 recibió 2 de `entrar()`, pero con `getLibres()` leyó 0, porque mientras tanto habían entrado Coche-7 y Coche-8. Cada llamada es `synchronized` por separado, pero las dos juntas no forman una sola sección crítica. Por eso hay que devolver el valor desde dentro.

**4. Quita `synchronized` solo de `salir()`. ¿Qué comprobación puede fallar ahora?**

«La caja cuadra». De 20 ejecuciones, en 4 salió ERROR con 4 € en vez de 6 €. Dos coches que salen casi a la vez leen el mismo `recaudado`, esperan los 10 ms del cajero y los dos escriben lo mismo, así que se pierde un pago. También podría fallar «quedan 3 plazas libres», porque `libres++` tampoco es atómico, aunque a mí no me salió.

### Nivel 3

**5. Cambia `new Semaphore(PLAZAS, true)` por `new Semaphore(PLAZAS)`. ¿Siguen entrando en orden de llegada? ¿Qué problema podría aparecer con muchos coches?**

En mis 15 ejecuciones los coches 4 a 7 siguieron entrando en orden. Es porque aquí todos llegan al principio y después ya no llega nadie más que pueda colarse. Pero sin `true` el semáforo no garantiza el orden: si un coche nuevo llega justo cuando se libera una plaza, puede quitársela al que lleva rato esperando. Con muchos coches llegando todo el rato, algún coche podría quedarse esperando muchísimo o no entrar nunca (inanición).

**6. Mueve `plazas.release()` fuera del `finally`, justo después de pagar. ¿En qué situación dejaría de funcionar?**

Cuando salta una excepción mientras el coche está dentro. Lo probé provocando una «avería» (una `RuntimeException`) en Coche-2 mientras estaba aparcado. Con el `release()` fuera del `finally`, esa plaza no se devolvió: al cerrar el semáforo tenía 2 permisos y salió ERROR en «el semáforo tiene sus 3 permisos». El parking se queda con una plaza menos para siempre. Con el `finally`, la misma avería no rompe nada y todo sale OK.

**7. ¿Qué pasaría si el cajero fuera `new Semaphore(2)`? ¿Y `new Semaphore(0)`?**

- Con `Semaphore(2)` pueden pagar dos conductores a la vez. En la salida se ve, por ejemplo, Coche-1 pagando a 0,46 s y Coche-3 a 0,48 s, y cada pago tarda 50 ms, así que estaban a la vez en el cajero. Todo salió OK porque la `Caja` es `synchronized` y el dinero no se pierde, pero ya no es «un único cajero».
- Con `Semaphore(0)` nadie puede pagar nunca. Los coches 1, 2 y 3 se quedan esperando en `cajero.acquire()` sin soltar su plaza, los coches 4 a 7 se quedan esperando plaza en `plazas.acquire()` y el programa se cuelga (no llega al cierre). Solo el Coche-8 termina, porque se cansa a los 400 ms y se va. Lo comprobé con un volcado de hilos: los 7 coches estaban en WAITING.

### Nivel 4

**8. En el panel, ¿en qué estado está un coche que espera plaza? ¿Y uno que está aparcado? ¿Por qué no son el mismo?**

El que espera plaza sale en `WAIT` (WAITING) y el que está aparcado en `TWAIT` (TIMED_WAITING). Por ejemplo: `LIBRES 0 | C1=TWAIT C2=TWAIT C3=WAIT C4=TWAIT C5=WAIT ...`. Son distintos porque el que espera plaza ha llamado a `wait()` sin tiempo: no sabe cuándo se despertará y depende de que otro haga `notifyAll()`. El aparcado está en `Util.dormir()`, es decir, en `Thread.sleep()` con un tiempo fijo, y se despierta solo cuando pasa ese tiempo.

**9. Cambia `notifyAll()` por `notify()`. Aquí sigue funcionando. ¿En qué tipo de programa dejaría de funcionar?**

Lo probé 10 veces y salió todo OK, porque aquí todos los que esperan esperan lo mismo (una plaza), así que da igual a cuál despierte `notify()`. Dejaría de funcionar cuando en el mismo objeto esperan hilos por condiciones distintas, como en el productor-consumidor: unos esperan «buffer no lleno» y otros «buffer no vacío». Si un consumidor saca un elemento y `notify()` despierta a otro consumidor en vez de a un productor, ese consumidor ve que sigue vacío y vuelve a dormir. El aviso se pierde y pueden acabar todos dormidos (el programa se cuelga).

**10. Cambia el `while` por `if` y ejecuta varias veces. ¿Qué comprobación falla? Explica con una secuencia concreta de coches por qué ocurre.**

Falla «Nunca hubo más coches que plazas» en las 10 ejecuciones que hice, con un máximo de 7/3, y el panel llega a `libres` negativo. La secuencia de una ejecución:

1. Entran Coche-1, Coche-2 y Coche-3 y `libres` queda en 0.
2. Coche-4, Coche-5, Coche-6, Coche-7 y Coche-8 ven 0 y hacen `wait()`.
3. Sale Coche-1: `libres` pasa a 1 y `notifyAll()` despierta a los cinco.
4. Coche-4 coge el cerrojo primero, hace `libres--` y entra (libres 0).
5. Coche-5 coge el cerrojo después. Con `if` no vuelve a comprobar la condición, así que hace `libres--` y entra con libres -1. Lo mismo hacen Coche-6 (-2), Coche-8 (-3) y Coche-7 (-4).

Al final hay 7 coches dentro con 3 plazas. Con `while`, cada coche que despierta vuelve a mirar `libres`, ve que es 0 y se vuelve a dormir. Por eso en el código correcto aparece «espera: parking lleno» varias veces para el mismo coche.
