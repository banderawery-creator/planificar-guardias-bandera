PLANIFICADOR DE GUARDIAS BANDERA — versión inicial

REQUISITOS
- Android Studio reciente.
- JDK 17.
- Conexión a Internet en Android Studio la primera vez para descargar Gradle y dependencias.

ABRIR Y COMPILAR
1. Descomprime PlanificadorGuardiasBandera.zip.
2. Abre Android Studio y selecciona Open.
3. Selecciona la carpeta PlanificadorGuardiasBandera.
4. Espera a que termine Gradle Sync.
5. Pulsa Run para probar en un teléfono Android conectado o emulador.
6. Para crear APK: Build > Build Bundle(s) / APK(s) > Build APK(s).

FUNCIONES INCLUIDAS
- Registro de hasta 30 personas.
- Un único grupo por persona: Oficial de Guardia o Control de Averías.
- Disponibilidad individual por días del mes.
- Generación de un puesto por grupo cada día.
- Evita repetir al día siguiente dentro del mismo grupo.
- Intenta repartir los servicios de forma equilibrada.
- Guarda la lista y disponibilidad localmente en el teléfono.

LIMITACIONES DE ESTA VERSIÓN
- Es un prototipo inicial: no incluye todavía edición manual de asignaciones ni exportación a PDF/Excel.
- La asignación automática usa una estrategia voraz equilibrada; si informa que no puede completar el mes, puede existir otra combinación válida que requiera un algoritmo de búsqueda más avanzado.
- Las guardias generadas deben ser revisadas y aprobadas por el responsable antes de usarse.
- No sincroniza datos entre teléfonos.
