# Encender el Robot

<img src="https://github.com/user-attachments/assets/cf9b965f-37e7-42a4-9037-5b9689da3bdd" alt="Descripción de la imagen" width="500"/>

El primer paso para encender a Donatello es conectar la llave:

<img src="https://github.com/user-attachments/assets/a7bbeeb7-c8cd-43f1-b566-a07d6fece120" alt="Descripción de la imagen" width="500"/>

<img src="https://github.com/user-attachments/assets/21756c8c-0600-4bc5-852f-c3f230bec9d6" alt="Descripción de la imagen" width="500"/>


# Conexión

Vamos a los ajustes del ordenador, al apartado de *Red e Internet*.

<img src="https://github.com/user-attachments/assets/8fb9b068-933e-4a36-995a-49b28bfcc90b" alt="Descripción de la imagen" width="500"/>

Necesitamos que el portátil y el NUC estén en la misma red. Tenemos dos alternativas:
* Convertir el portátil en un punto de acceso: este será el método utilizado cuando se lleve el robot a eventos fuera del taller.
* Conectar el portátil y el NUC a Roborescue_5G: es la red del taller.

Para el primer método hay que activar la *Zona con cobertura inalámbrica móvil*.

<img src="https://github.com/user-attachments/assets/9eab3a61-fe05-4743-9113-1ecc6bb902f4" alt="Descripción de la imagen" width="500"/>

Esperamos a que se conecte el dispositivo *Nuc1*.

<img src="https://github.com/user-attachments/assets/2a7d00ef-d7a8-4364-9030-f273463ced57" alt="Descripción de la imagen" width="500"/>

Una vez estén el portátil y el NUC conectados, abrimos la aplicación *Escritorio remoto*.

<img src="https://github.com/user-attachments/assets/3df5fb7f-9007-4ee2-8263-213b3b228361" alt="Descripción de la imagen" width="500"/>

Entramos al Nuc1 del robot.

<img src="https://github.com/user-attachments/assets/29f5338b-8840-4c8f-9bc9-a0c4760b08dc" alt="Descripción de la imagen" width="500"/>

<img src="https://github.com/user-attachments/assets/7a95b15f-db8f-40a2-bb53-04a7b2446e80" alt="Descripción de la imagen" width="500"/>

# Lanzar MATLAB/SIMULINK

Una vez dentro, abrimos *Matlab R2023b*.

<img src="https://github.com/user-attachments/assets/0777f302-3917-4c04-899c-4edaabc042a4" alt="Descripción de la imagen" width="500"/>

Abrimos el proyecto haciendo doble clic en el archivo *C:\Users\Nuc1\MATLAB\Projects\Donatello_v2024\Vehiculo_Rescate.prj*.

![WIKI_8](https://github.com/user-attachments/assets/2eee6b43-18ea-4606-b740-fa62bc81455a)

Abrimos el archivo de Simulink *Control_Pc.slx*.

![WIKI_9](https://github.com/user-attachments/assets/b9340a28-5dcd-438b-aedb-b429b6e0c2f8)

![WIKI_10](https://github.com/user-attachments/assets/e16d0deb-e075-4296-ae6a-436ad2994e7e)

Pulsamos el botón de RUN

![WIKI_11](https://github.com/user-attachments/assets/08633557-b9c5-46e8-867b-2ad394e20d74)

# CONTROL MANUAL

Para controlar a Donatello se usa un mando de Xbox.

<img src="https://github.com/user-attachments/assets/936f5a1b-c751-4401-8a98-6d0fbc2cf615" alt="Imagen Xbox" width="600"/>

* Encender mando - Botón central X

* Activar movimiento - Botón con 3 rayas

* Adelante/Atrás - Joystick izquierdo

* Izquierda/Derecha - Joystick derecho

* Rotar sobre sí mismo - L2/R2

* Detener robot -  L1 y R1 a la vez


---


En el proyecto hay dos archivos importantes:

* Control_Pc/Control_Pc.slx: este programa se ejecuta en el NUC, y es el que recibe los datos del mando y se comunica con el Arduino. Para ejecutarlo, arriba en la pestaña de *Simulation*, pulsar el botón *Run*.
* Control_Vehiculo/Control_Vehiculo_new_MCI_MCD.slx: este programa se carga en el Arduino, y es el que controla el movimiento del robot. Para cargar el programa en el Arduino, arriba en la pestaña de *Hardware*, pulsar el botón *Build, Deploy & Start*. Esto solamente hace falta hacerlo la primera vez que se pone en marcha el robot, o cuando se cambia el programa. 
