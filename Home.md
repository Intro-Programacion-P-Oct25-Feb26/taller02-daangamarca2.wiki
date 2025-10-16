Taller 2 (Laboratorio): Configuración de uso de Git y GitHub
## Actividades
# Cambio en GitHub
* Este cambio fue hecho directamente en GitHub
En el presente repositorio realizar la siguientes tareas:

1. Clonar (git clone) el repositorio en sus máquinas personales; usar git-bash
<img width="870" height="145" alt="image" src="https://github.com/user-attachments/assets/3cec0a52-23cb-4709-8512-1f8911147783" />

2. Crear un proyecto con el **IDE de programación Netbeans**, llamado **proyecto01**, el proyecto debe **ser ubicado en la carpeta** creada mediante el proceso de clonación.
<img width="419" height="124" alt="image" src="https://github.com/user-attachments/assets/c2faa780-daa3-420c-b577-62acbece1c23" />

3. En la clase Java (.java) creada mediante el proyecto de Netbeans, agregar el siguiente texto, **dentro del método main**, para que se presente dicha información al ejecutar el programa:

```
Ejemplo básico de Java
Versionado a través de Git
Manejado desde GitHub
```
<img width="562" height="207" alt="image" src="https://github.com/user-attachments/assets/3e9c0f60-42b5-489c-adc5-a18be45b1109" />

  Recuerde usar la sentencia

```java
System.out.println("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub");
```
4. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada, pwd)
<img width="465" height="66" alt="image" src="https://github.com/user-attachments/assets/7e03fdb7-6e74-4b08-b3e6-db6553b7bcce" />

5. Ejecutar el comando

git status
Analizar la salida en consola
<img width="743" height="205" alt="image" src="https://github.com/user-attachments/assets/90d4648d-14ce-4bdd-9f46-8a5f8a49060a" />


6. Ejecutar el comando

```
git add .
```
<img width="733" height="61" alt="image" src="https://github.com/user-attachments/assets/4669dd95-1598-4235-99aa-a73061d44fb6" />

7. Ejecutar el comando

```
git commit -a -m "primer commit"
```
<img width="773" height="222" alt="image" src="https://github.com/user-attachments/assets/2320cf7a-8d08-470b-99d2-8bf42444c27c" />

8. Ejecutar el comando

```
git push
```
Es posible que deba usar el proceso de autenticación con el token (creado previamente)
<img width="781" height="181" alt="image" src="https://github.com/user-attachments/assets/d46c50d9-95c3-48c9-8e9c-29143ccf0328" />


9. Verificar que el repositorio en su cuenta de GitHub esté actualizado; en caso de no estar actualizado, **debe revisar los casos previos**.

10. Regresar al IDE Netbeans, en su máquina persona y modificar la clase de Java creada en el proyecto de Netbeans, con el siguiente texto, para que se muestre cuando se ejecute el programa:

```
Ejemplo de Java
Manejado desde GitHub
Versionado a través de Git
Creado por <ubicar su usuario de github>
```
<img width="582" height="200" alt="image" src="https://github.com/user-attachments/assets/8a8d0d6a-2f2c-44b1-b28c-f729ffcdd192" />
11. Ejecutar el comando
```
git add .
```
En esta **circunstacia el comando git add sería opcional**; pues, no hay archivos nuevos que gestionar, solo archivos modificados.
<img width="722" height="55" alt="image" src="https://github.com/user-attachments/assets/08be517e-e4e1-4e22-bc2a-191cc1756072" />

12. Ejecutar el comando

```
git commit -a -m "segundo commit"
```
<img width="753" height="62" alt="image" src="https://github.com/user-attachments/assets/8238ea04-e590-4498-aa46-0ba57f87976b" />

13. Ejecutar el comando

```
git push
```
<img width="755" height="201" alt="image" src="https://github.com/user-attachments/assets/cda43c7f-3193-44df-aa4a-d4a39045b8d1" />

14. Verificar que el repositorio en su cuenta de github esté actualizado.

15. Crear un proyecto con el **IDE de programación Netbeans**, llamado proyecto02, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.
<img width="300" height="145" alt="image" src="https://github.com/user-attachments/assets/849626e2-4614-4b51-ad22-9b7dd02c0f45" />

16. En la clase de Java creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente al ejecutar el programa:

```
Ejemplo dos básico de Java
Versionado a través de Git
Manejado desde GitHub
Además se usar GitHubClassroom
```
<img width="449" height="179" alt="image" src="https://github.com/user-attachments/assets/eb026994-a699-4ffe-b51a-9b6495b94a1d" />

17. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada)
18. Ejecutar el comando

```
git status
```
Analizar la salida en consola
<img width="826" height="274" alt="image" src="https://github.com/user-attachments/assets/5088ac85-b7b2-49de-b3d0-3c0e5731d2cd" />

19. Ejecutar el comando

```
git add .
```
<img width="797" height="55" alt="image" src="https://github.com/user-attachments/assets/011a6111-61d7-4ec0-9eac-b4c42444947c" />

20. Ejecutar el comando

```
git commit -a -m "tercer commit, trabajando con Git y GitHubClassroom"
```
<img width="741" height="204" alt="image" src="https://github.com/user-attachments/assets/73a4fead-8268-40be-9950-fd6b791c95e5" />

21. Ejecutar el comando

```
git push
```
<img width="762" height="192" alt="image" src="https://github.com/user-attachments/assets/2b02551f-bffe-49fd-a298-2cef55d5b6be" />

22. Verificar que el repositorio en su cuenta de **GitHub** esté actualizado.

23. Simular un cambio remoto, para ello se generará un cambio directo en la plataforma GitHub

* Localiza el archivo README.md
* Haz clic en el ícono de edición (lápiz) para modificar el archivo directamente en GitHub.
* Agrega una línea de texto simple, como:

```md
# Cambio en GitHub
* Este cambio fue hecho directamente en GitHub
```
* Haz Commit del cambio directamente en la interfaz web de GitHub (usando el botón "Commit changes")
* **Atención**: El repositorio en GitHub tiene un commit que tu máquina local aún no tiene.

24. Sincronizar cambios a la Máquina Local (Usando git pull)
* Regresar a Git-Bash en tu máquina local (dentro de la carpeta clonada)
* Analizar la salida en consola: Git mostrará que ha descargado un commit y ha fusionado (merged) los cambios en tu rama local.
<img width="791" height="236" alt="image" src="https://github.com/user-attachments/assets/5458f836-3254-4845-bc1c-69ee12f16f7a" />

25. Verificar la integración del Cambio

* Abrir el archivo README.md y verificar que la línea que agregaste en GitHub
