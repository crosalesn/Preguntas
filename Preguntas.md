# Cuestionario Técnico

Este cuestionario consta de 20 preguntas con una escala de puntaje sugerida de 1 a 4.

## ‼️Por favor lea cada pregunta en voz alta y contestela en menos de 1 minuto.

## Programación Orientada a Objetos y Java

**1. ¿Qué diferencia hay entre una interfaz y una clase abstracta?**

**2. ¿Qué es y para qué sirve un constructor de una clase?**

**3. Explica la siguiente sintaxis:**

```java
public abstract class FiscalDocument extends Document
```

## Estructuras de Datos

**4. Contexto de Estructuras de datos:**
- ¿Sabes lo que es una lista enlazada?
- ¿Sabes lo que es un árbol binario?

## Herramientas y Build Systems

**5. Explique para qué sirve un archivo `pom.xml` y para qué sirve el comando `mvn package`.**

## Frameworks (Spring / Hibernate)

**6. En ORMs como Hibernate existe el decorador `@Transactional`. Explique su propósito.**

**7. Explique, en relación con el decorador `@Transactional` y llamadas HTTP, por qué es una mala práctica lo realizado en el siguiente código:**

```java
package com.ejemplo.demo.service;

import com.ejemplo.demo.model.Persona;
import com.ejemplo.demo.repository.PersonaRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.client.RestTemplate;

@Service
public class PersonaService {

    private final PersonaRepository personaRepository;
    private final RestTemplate restTemplate;

    public PersonaService(PersonaRepository personaRepository) {
        this.personaRepository = personaRepository;
        this.restTemplate = new RestTemplate();
    }

    @Transactional
    public void crearPersonaYNotificar() {

        // 1. Operación de base de datos que queda dentro de la transacción
        Persona persona = new Persona();
        persona.setNombre("Cristopher");
        persona.setEdad(32);
        personaRepository.save(persona);
        
        // 2. Llamada a una API externa
        String url = "https://api.externa.com/notificar?nombre=" + persona.getNombre();
        String respuesta = restTemplate.getForObject(url, String.class);

        if (respuesta == null || !respuesta.equals("OK")) {
            throw new RuntimeException("Error notificando API externa");
        }

        // 3. Si todo sale bien, al final del método el commit se ejecuta
    }
}
```

## Bases de Datos

**8. En bases de datos relacionales, explique qué es un "Deadlock".**

## Protocolos y Redes

**9. En comunicación HTTP:**
- ¿Qué significa un Status Code **403**?
- ¿Qué significa un Status Code **401**?
- ¿Qué diferencia tienen?

**10. Explique a qué se debe el siguiente error común en aplicaciones Java:**

```text
Exception in thread "main" java.lang.OutOfMemoryError: Java heap space
```

**11. Explique la salida del siguiente comando:**

```bash
$ wget myveryunusualrandomdomain.cl
--2025-12-03 15:50:55--  http://myveryunusualrandomdomain.cl/
Resolving myveryunusualrandomdomain.cl (myveryunusualrandomdomain.cl)... failed: Name or service not known.
wget: unable to resolve host address ‘myveryunusualrandomdomain.cl’
```

**12. Conectividad y Redes:**
Usted tiene acceso por SSH a un servidor Linux (RedHat). Le están solicitando que valide si el firewall de la red le permite establecer conexión con una API REST alojada en `https://api.mi-empresa-exitosa.com`.
Explique cómo validaría que exista conectividad desde el servidor Linux hacia la API.

## Servidores y Despliegue

**13. Configuración de Servidores:**
En un servidor Apache Tomcat, le piden cambiar el puerto donde escucha una aplicación. Solamente tiene acceso por SSH al servidor donde está alojado el servidor Tomcat. ¿Qué debe hacer para cambiar el puerto donde escucha la aplicación?

**14. Concurrencia:**
Al realizar programación asíncrona, explique qué es una **"Condición de Carrera"** o **"Race Condition"**.

**15.**
Un cliente le indica que tienen una aplicación de consola que realiza un ETL. No tienen acceso al código fuente de la aplicación, solamente tienen un archivo `.jar`.
Le solicitan cambiar la dirección IP de la base de datos donde se conecta el programa. ¿Cómo procedería para cambiar la IP del programa sin acceso al código fuente?

**16. Frontend:**
En el contexto de frontend, explique qué diferencia fundamental hay entre una aplicación hecha con **JSP (Java Server Pages)** y una aplicación tipo **SPA (Single Page Application)** construida con ReactJS o Angular.

## Arquitectura de Software

**17. Monolito vs Microservicios:**
Mencione al menos dos ventajas y dos desventajas principales de utilizar una arquitectura de **Microservicios** frente a una arquitectura **Monolítica**.

**18. Principios de Diseño:**
En arquitectura de software, se busca a menudo el **"Bajo Acoplamiento"** (Low Coupling) y la **"Alta Cohesión"** (High Cohesion). Explique brevemente qué significa cada concepto y por qué son deseables.

## Aplicación Real

**19. Diseño de Sistema (Caso Práctico):**

**Contexto:**
Una organización benéfica requiere un sistema de gestión académica para un colegio de escasos recursos.

**Requerimientos Principales:**
*   **Gestión:** Administración de cursos, asignaturas, profesores y alumnos.
*   **Funcionalidad Clave:** Registro de notas por asignatura y generación de informes anuales en PDF por alumno.
*   **Ciclo Escolar:** El sistema debe manejar la información de cada año escolar de forma independiente (histórico segregado de alumnos, profesores y notas por año).

**Desafío:**
Defina la arquitectura de alto nivel para este sistema justificando sus decisiones técnicas:
*   ¿Qué motor de base de datos elegiría y por qué?
*   ¿Qué stack tecnológico (Frontend/Backend) utilizaría?
*   ¿Qué estrategia de infraestructura/despliegue propone?
*   ¿Qué relaciones identifica entre las entidades principales?

**20. Estimación y Planificación:**

Para la primera fase del proyecto descrito anteriormente, se requiere desarrollar un **Producto Mínimo Viable (MVP)** que incluya:
1.  **Autenticación:** Sistema de login seguro.
2.  **Gestión (CRUD):** Módulos administrativos para Profesores, Cursos (asignación de profesor jefe) y Asignaturas.

Solo se requieren estas funcionalidades descritas en esta primera versión.

Basado en su experiencia, **estime el esfuerzo en días** necesario para implementar este MVP listo para pruebas (incluyendo diseño, desarrollo y pruebas básicas). Justifique brevemente su estimación.