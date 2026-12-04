# Guía de Convenciones: Capa de Servicio y Acceso a Datos (Service / DAO)

Este documento reúne algunas convenciones prácticas que nos ayudarán a mantener nuestro código limpio, fácil de leer y sencillo de mantener. El objetivo no es imponer reglas rígidas, sino evitar trabajo extra durante las revisiones de código (*Pull Requests*) y asegurarnos de que todos sigamos el mismo criterio.

---

> **💡 Sobre esta guía y mis proyectos anteriores:**  
> Este documento nace de mi propia experiencia trabajando en los proyectos que ves en este perfil y de la necesidad de poner orden conforme fueron creciendo. Por eso, notarás que varios de los repositorios más antiguos no siguen estas reglas al pie de la letra, ya que fueron creados antes de definir este estándar.  
>  
> A partir de ahora, estas convenciones son mi base de trabajo para todos los desarrollos nuevos y las estoy adoptando poco a poco en el mantenimiento de mis sistemas existentes, mirando hacia adelante sin reescribir su historial.

---

## 1. Principio General: Evitar la indirección innecesaria

En nuestras clases de lógica de negocio (`Service` o `BusinessLogic`), **evitemos crear métodos privados que funcionen únicamente como "pasamanos" (delegación pura)** hacia un DAO o Repositorio sin agregar lógica adicional.

Crear métodos envoltorio (*wrappers*) con exactamente la misma firma que el DAO **no desacopla el código**; solo añade ruido visual, obliga a saltar entre líneas para entender el flujo y multiplica los lugares donde hay que hacer cambios si la firma del método evoluciona.

---

## 2. Ejemplo Práctico

### ❌ Lo que buscamos evitar (Indirección gratuita)
El método privado `buscarPorEmpleadoFechaEntradaSalida` no aporta validaciones, transformaciones ni manejo de excepciones; simplemente redirige la llamada.

```java
public class AsistenciaService {

    private final AsistenciaDAO asistenciaDAO;

    public void registrarAsistencia(Empleado empleado, LocalDate fechaEntrada, LocalDate fechaSalida) {
        // ... reglas de validación ...
        
        // Obliga a quien lee el código a saltar a otro método sin necesidad
        Asistencia asistencia = this.buscarPorEmpleadoFechaEntradaSalida(empleado, fechaEntrada, fechaSalida);
        
        // ... continúa la lógica de negocio ...
    }

    // ❌ Innecesario: misma firma y sin lógica adicional
    private Asistencia buscarPorEmpleadoFechaEntradaSalida(Empleado empleado, LocalDate fechaEntrada, LocalDate fechaSalida) {
        return asistenciaDAO.buscarPorEmpleadoFechaEntradaSalida(empleado, fechaEntrada, fechaSalida);
    }
}
```

### ✅ Lo que preferimos (Llamada directa y clara)
Si el método del DAO ya tiene un nombre descriptivo y no necesitamos hacer nada extra al obtener el dato, lo invocamos directamente.

```java
public class AsistenciaService {

    private final AsistenciaDAO asistenciaDAO;

    public void registrarAsistencia(Empleado empleado, LocalDate fechaEntrada, LocalDate fechaSalida) {
        // ... reglas de validación ...
        
        // ✅ Lectura directa y lineal
        Asistencia asistencia = asistenciaDAO.buscarPorEmpleadoFechaEntradaSalida(empleado, fechaEntrada, fechaSalida);
        
        // ... continúa la lógica de negocio ...
    }
}
```

---

## 3. ¿Cuándo SÍ está justificado extraer un método privado para llamar a un DAO?

Encapsular la llamada a un DAO en un método privado es una excelente práctica cuando cumple **al menos una** de las siguientes condiciones:

### 1. Regla de negocio o validación asociada
El método consulta el dato y toma una decisión inmediata sobre él (por ejemplo, lanzar una excepción de negocio si el registro no existe).

```java
// ✅ Justificado: encapsula una validación reutilizable
private Asistencia obtenerAsistenciaObligatoria(Empleado empleado, LocalDate entrada, LocalDate salida) {
    Asistencia asistencia = asistenciaDAO.buscarPorEmpleadoFechaEntradaSalida(empleado, entrada, salida);
    if (asistencia == null) {
        throw new ReglaNegocioException("No existe registro de asistencia para el periodo indicado.");
    }
    // ... otras reglas de validación ...

    return asistencia;
}
```

### 2. Orquestación de múltiples fuentes
Se requiere consultar dos o más DAOs distintos y combinar sus resultados para construir una respuesta o validar un estado.

```java
// ✅ Justificado: coordina información de dos DAOs diferentes
private boolean tieneJustificanteValido(Empleado empleado, LocalDate fecha) {
    Asistencia asistencia = asistenciaDAO.buscarPorFecha(empleado, fecha);
    Permiso permiso = permisoDAO.buscarPermisoAprobado(empleado, fecha);
    
    return asistencia == null && permiso != null;
}
```

### 3. Transformación o preparación de parámetros
Es necesario procesar, formatear o calcular valores antes de enviárselos al DAO, o convertir el resultado a otro tipo de objeto (como un DTO) antes de devolverlo.

```java
// ✅ Justificado: prepara los parámetros (rango del mes) antes de consultar
private List<Asistencia> obtenerAsistenciasDelMesActual(Empleado empleado) {
    LocalDate hoy = LocalDate.now();
    LocalDate inicioMes = hoy.withDayOfMonth(1);
    LocalDate finMes = hoy.withDayOfMonth(hoy.lengthOfMonth());
    
    return asistenciaDAO.buscarPorRangoFechas(empleado, inicioMes, finMes);
}
```

---

## 4. Checklist rápido antes de abrir un Pull Request

Antes de extraer una consulta a un método privado, revisemos estos puntos:

- [ ] ¿Este método hace algo más que llamar al DAO con exactamente los mismos parámetros?
- [ ] ¿El nombre del método privado expresa una intención de negocio nueva que el nombre del DAO no comunica por sí solo?
- [ ] ¿El método se reutiliza en varios lugares aportando validación, orquestación o transformación?

Si la respuesta a estas preguntas es **no**, mantengamos la llamada directa al DAO. ¡Tu futuro yo y tus compañeros de equipo lo agradecerán! 🚀

---

