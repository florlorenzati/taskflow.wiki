***Alumna:*** María Florencia Lorenzati

***Módulo Programador Web:*** Programación II -Programador Web II - Desarrollo de Software

# Gestión del proyecto TaskFlow

Para estructurar la gestión trabajaría con un enfoque ágil, en etapas cortas y probando cada una antes de pasar a la siguiente. Primero el backend, después el frontend y la documentación a la par. Cada etapa se corresponde con un issue y una rama. 

### Requerimientos
Relevaria los requerimientos a partir de lo que espera el cliente, que en este caso es el enunciado de TaskFlow. La empresa necesita terminar un sistema de gestión de tareas y requiere que se identifiquen y corrijan los errores del backend y del frontend para que funcione correctamente. 

El sistema necesita resolver dos funciones principales: 
- Listar las tareas existentes en pantalla mostrando su estado: completada o pendiente. 
- Permitir registrar nuevas tareas a través de la API (endpoint `POST /api/tareas/`) 

Además como criterios de calidad para la entrega: 
- Interfaz web simple y clara para visualizar las tareas 
- Código ordenado y sin errores tanto en backend como en el frontend

### Control de versiones
Para el manejo del código organicé las ramas de la siguiente manera: 
- main: versión final y estable de entrega
- develop: integración de lo que se va terminando
- feature/backend, feature/frontend y feature/documentacion: una rama por tarea

### Issues, milestone y tablero 
Armé un flujo de trabajo acotado para organizar y hacer seguimiento de las tareas: 
- Creé un issue por área (backend, frontend y documentación) para dividir el trabajo en subtareas claras y tener un registro de lo pendiente. 
- Los agrupé en un [milestone](https://github.com/florlorenzati/taskflow/milestone/1) para medir el avance general hacia la fecha límite. 
- Armé uel [tablero Kanban](https://github.com/users/florlorenzati/projects/1/views/1) sencillo con columnas Todo, In Progress, QA y Done para visualizar en qué estado está cada tarea.

### Pruebas y mejoras 
- Probe los endpoints GET y POST de /api/tareas/ desde Django REST Framework y verifiqué que se visualice corerectamente el listado de tareas en el navegador con el backend corriendo 
- Los errores los fui detectando a partir de los mensajes de la terminal y del navegador corrigiéndolos de a poco
- Sumé algunas mejoras en el frontend en cuanto a modernización de sintaxis y estilos sencillos con bootstrap y css
