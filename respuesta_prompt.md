Para guiarte en la construcción de un proyecto CRUD de empleados con Flutter y Firebase utilizando la metodología **Antigravity**, he preparado una práctica estructurada. Este plan combina la configuración técnica del proyecto con la creación de agentes inteligentes para automatizar el desarrollo.

### 📁 1. Estructura de Carpetas del Proyecto

Lo primero es crear la estructura del proyecto en Flutter, incluyendo la carpeta `crudconstruccion`. Esta organización modular facilitará tanto el desarrollo manual como la colaboración con los agentes.

```
crud_empleados/
├── lib/
│   ├── main.dart
│   ├── models/
│   │   └── empleado.dart          # Modelo de datos del empleado
│   ├── services/
│   │   └── firestore_service.dart # Servicio para operaciones CRUD
│   ├── screens/
│   │   ├── home_screen.dart       # Pantalla principal con la lista de empleados
│   │   └── empleado_form.dart     # Formulario para crear/editar empleados
│   └── widgets/
│       └── empleado_tile.dart     # Widget para mostrar cada empleado en la lista
├── pubspec.yaml                    # Dependencias del proyecto
└── .agents/                        # Carpeta de configuración para Antigravity
    ├── rules/
    │   └── flutter-firebase.md     # Reglas de estilo y arquitectura para los agentes
    ├── skills/
    │   └── firestore-crud.md      # Habilidad para generar operaciones CRUD
    └── workflows/
        └── build-employee-crud.md  # Flujo de trabajo para construir el módulo CRUD
```

### 🤖 2. Trabajar con Antigravity: Metodología y Configuración

Antigravity es una plataforma de desarrollo que utiliza agentes de IA para automatizar tareas. La clave para usarla eficazmente es definir **Roles, Skills (Habilidades) y Workflows (Flujos de Trabajo)**.

*   **Roles:** Se definen de manera implícita a través de las habilidades y flujos de trabajo. Por ejemplo, puedes crear agentes con roles como "Arquitecto Flutter", "Desarrollador de Servicios" o "QA".
*   **Skills (Habilidades):** Son paquetes de conocimiento reutilizables que instruyen a un agente sobre cómo realizar una tarea concreta. Por ejemplo, una habilidad para generar automáticamente el código de un servicio CRUD de Firestore.
*   **Workflows (Flujos de Trabajo):** Son los orquestadores que guían a los agentes a través de un plan de acción estructurado y de múltiples pasos. Un flujo de trabajo podría ser `/build-employee-crud`, que ejecutaría una serie de pasos para construir todo el módulo.

Para este proyecto, configuraremos Antigravity en el entorno de desarrollo para que utilice estas definiciones.

1.  **Instalación:** Descarga e instala Google Antigravity en tu equipo.
2.  **Configuración del Proyecto:** Crea una carpeta llamada `.agents` en la raíz de tu proyecto Flutter. Dentro de ella, crea las subcarpetas `rules`, `skills` y `workflows`.
3.  **Definición de Archivos de Configuración:** Dentro de estas subcarpetas, crearemos archivos en formato Markdown (`.md`) con instrucciones en lenguaje natural para los agentes.

#### ⚙️ Ejemplo de Configuración para Antigravity

Aquí tienes ejemplos del contenido de los archivos de configuración que guiarán a los agentes.

*   **Regla (`rules/flutter-firebase.md`):** Establece las restricciones y estándares.
    ```markdown
    # Reglas de Estilo y Arquitectura para Flutter con Firebase

    ## Estilo de Código
    - Usar siempre el estilo de código oficial de Dart (PascalCase para clases, camelCase para métodos y variables).
    - Aplicar `dart format` a todo el código generado.

    ## Arquitectura
    - Seguir el patrón de diseño MVC o MVVM.
    - Mantener la lógica de negocio separada de la interfaz de usuario.
    - Utilizar `cloud_firestore` para todas las operaciones de base de datos.
    - Los modelos de datos deben ser inmutables.

    ## Buenas Prácticas
    - Incluir manejo de errores en todas las operaciones asíncronas.
    - Documentar las funciones y clases complejas.
    - Usar `StreamBuilder` para leer datos en tiempo real de Firestore.
    ```

*   **Habilidad (`skills/firestore-crud.md`):** Define cómo implementar las operaciones CRUD.
    ```markdown
    # Habilidad: Implementar Servicio CRUD de Firestore para Empleados

    ## Objetivo
    Generar el código Dart necesario para realizar operaciones Create, Read, Update y Delete (CRUD) en una colección `empleados` de Firestore.

    ## Contexto
    Se requiere un servicio robusto para interactuar con Firestore. La colección `empleados` tendrá los siguientes campos: `nombre` (String), `fechaNacimiento` (DateTime) y `salario` (double).

    ## Instrucciones
    1.  **Crear el Modelo de Datos (`models/empleado.dart`):** Generar una clase `Empleado` con un constructor, campos finales y un método `fromFirestore` para convertir un `DocumentSnapshot` en una instancia de `Empleado`.
    2.  **Crear el Servicio (`services/firestore_service.dart`):** Generar una clase `FirestoreService` que contenga los siguientes métodos:
        - `Future<void> addEmpleado(Empleado empleado)`
        - `Stream<List<Empleado>> getEmpleados()`
        - `Future<void> updateEmpleado(Empleado empleado)`
        - `Future<void> deleteEmpleado(String id)`
    3.  **Manejo de Errores:** Asegurarse de que cada método capture y maneje correctamente las excepciones de Firestore.
    ```

*   **Flujo de Trabajo (`workflows/build-employee-crud.md`):** Orquesta los pasos para construir el módulo completo.
    ```markdown
    # Flujo de Trabajo: Construir Módulo CRUD de Empleados

    Este flujo de trabajo, al ser invocado con `/build-employee-crud`, guiará a un agente de Antigravity para construir secuencialmente el módulo completo de empleados.

    ## Pasos
    1.  **Configurar Dependencias:** Verificar que `firebase_core` y `cloud_firestore` estén en `pubspec.yaml`. Si no, agregarlos.
    2.  **Inicializar Firebase:** Asegurar que `WidgetsFlutterBinding.ensureInitialized()` y `Firebase.initializeApp()` estén presentes en `main.dart`.
    3.  **Ejecutar Habilidad de CRUD:** Utilizar la habilidad `firestore-crud` para generar el modelo `Empleado` y el `FirestoreService`.
    4.  **Generar Pantalla Principal (`home_screen.dart`):** Crear una pantalla que use un `StreamBuilder` para mostrar la lista de empleados, y un `FloatingActionButton` para navegar al formulario de creación.
    5.  **Generar Formulario (`empleado_form.dart`):** Crear un formulario con `TextFormField`s para nombre, fecha de nacimiento y salario, con lógica para guardar o actualizar un empleado.
    6.  **Verificación Final:** Asegurar que la aplicación compile y se ejecute sin errores.
    ```

### ☁️ 3. Crear la Base de Datos en Firestore desde la Consola de Firebase

Sigue estos pasos para configurar el backend:

1.  **Crear Proyecto en Firebase:**
    *   Ve a la [Consola de Firebase](https://console.firebase.google.com/).
    *   Haz clic en "Crear un proyecto" y asígnale un nombre, por ejemplo, `crud-empleados-app`.
    *   Sigue los pasos para crearlo. Opcionalmente, puedes habilitar Google Analytics.

2.  **Crear la Base de Datos Firestore:**
    *   En el menú lateral de tu proyecto, ve a la sección "Desarrollo" y selecciona "Firestore Database".
    *   Haz clic en "Crear base de datos".
    *   Elige "Iniciar en modo de prueba" para simplificar el desarrollo (recuerda cambiar las reglas de seguridad para producción más adelante).
    *   Selecciona una ubicación para tu base de datos y haz clic en "Habilitar".

### 📚 4. Integración de Librerías e Implementación del CRUD en Flutter

Ahora, vamos a construir la aplicación Flutter manualmente, paso a paso. Este es el código que los agentes de Antigravity, siguiendo nuestras configuraciones, también podrían generar.

#### Paso 1: Crear el Proyecto Flutter

Abre tu terminal y ejecuta:

```bash
flutter create crud_empleados
cd crud_empleados
```

#### Paso 2: Agregar las Dependencias (`pubspec.yaml`)

Abre el archivo `pubspec.yaml` y agrega las librerías necesarias en la sección `dependencies`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^2.24.2
  cloud_firestore: ^4.13.1
  intl: ^0.18.0 # Para formatear fechas
```

Guarda el archivo y ejecuta `flutter pub get` en la terminal para descargar las dependencias.

#### Paso 3: Conectar Flutter con Firebase

1.  **Instalar Firebase CLI:** Sigue las instrucciones oficiales para instalar Firebase CLI en tu sistema operativo.
2.  **Instalar FlutterFire CLI:** Ejecuta el siguiente comando para instalar la herramienta que conecta Flutter y Firebase:
    ```bash
    dart pub global activate flutterfire_cli
    ```
3.  **Configurar el Proyecto:** Asegúrate de haber iniciado sesión en Firebase (`firebase login`). Luego, en la raíz de tu proyecto Flutter, ejecuta:
    ```bash
    flutterfire configure
    ```
    Selecciona el proyecto `crud-empleados-app` que creaste en la consola. Esto generará un archivo `lib/firebase_options.dart` con la configuración de tu proyecto.

#### Paso 4: Inicializar Firebase (`lib/main.dart`)

Modifica el archivo `lib/main.dart` para inicializar Firebase antes de que la aplicación se ejecute.

```dart
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:firebase_core/firebase_core.dart';
import 'package:flutter/material.dart';
import 'firebase_options.dart';
import 'screens/home_screen.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'CRUD Empleados',
      theme: ThemeData(primarySwatch: Colors.blue),
      home: const HomeScreen(),
    );
  }
}
```

#### Paso 5: Implementar el Modelo de Datos (`lib/models/empleado.dart`)

Crea el archivo `lib/models/empleado.dart` para definir la estructura de los datos de un empleado.

```dart
class Empleado {
  final String id;
  final String nombre;
  final DateTime fechaNacimiento;
  final double salario;

  Empleado({
    required this.id,
    required this.nombre,
    required this.fechaNacimiento,
    required this.salario,
  });

  // Convierte un Empleado a un Map para guardarlo en Firestore
  Map<String, dynamic> toFirestore() {
    return {
      'nombre': nombre,
      'fechaNacimiento': fechaNacimiento,
      'salario': salario,
    };
  }

  // Crea una instancia de Empleado desde un DocumentSnapshot de Firestore
  factory Empleado.fromFirestore(DocumentSnapshot doc) {
    Map<String, dynamic> data = doc.data() as Map<String, dynamic>;
    return Empleado(
      id: doc.id,
      nombre: data['nombre'] ?? '',
      fechaNacimiento: (data['fechaNacimiento'] as Timestamp).toDate(),
      salario: data['salario']?.toDouble() ?? 0.0,
    );
  }
}
```

#### Paso 6: Implementar el Servicio CRUD (`lib/services/firestore_service.dart`)

Crea el archivo `lib/services/firestore_service.dart`. Este servicio contendrá la lógica para interactuar con Firestore.

```dart
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:crud_empleados/models/empleado.dart';

class FirestoreService {
  final CollectionReference empleadosCollection =
      FirebaseFirestore.instance.collection('empleados');

  // CREATE: Agregar un nuevo empleado
  Future<void> addEmpleado(Empleado empleado) async {
    try {
      await empleadosCollection.add(empleado.toFirestore());
    } catch (e) {
      print('Error al agregar empleado: $e');
      rethrow; // Re-lanza la excepción para que la UI pueda manejarla
    }
  }

  // READ: Obtener la lista de empleados en tiempo real
  Stream<List<Empleado>> getEmpleados() {
    return empleadosCollection.snapshots().map((snapshot) {
      return snapshot.docs
          .map((doc) => Empleado.fromFirestore(doc))
          .toList();
    });
  }

  // UPDATE: Actualizar un empleado existente
  Future<void> updateEmpleado(Empleado empleado) async {
    try {
      await empleadosCollection.doc(empleado.id).update(empleado.toFirestore());
    } catch (e) {
      print('Error al actualizar empleado: $e');
      rethrow;
    }
  }

  // DELETE: Eliminar un empleado
  Future<void> deleteEmpleado(String id) async {
    try {
      await empleadosCollection.doc(id).delete();
    } catch (e) {
      print('Error al eliminar empleado: $e');
      rethrow;
    }
  }
}
```

#### Paso 7: Implementar la Interfaz de Usuario (UI)

**Pantalla Principal (`lib/screens/home_screen.dart`)**

```dart
import 'package:flutter/material.dart';
import 'package:crud_empleados/services/firestore_service.dart';
import 'package:crud_empleados/widgets/empleado_tile.dart';
import 'empleado_form.dart';

class HomeScreen extends StatelessWidget {
  final FirestoreService _firestoreService = FirestoreService();

  HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Lista de Empleados')),
      body: StreamBuilder<List<Empleado>>(
        stream: _firestoreService.getEmpleados(),
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.waiting) {
            return const Center(child: CircularProgressIndicator());
          }
          if (snapshot.hasError) {
            return Center(child: Text('Error: ${snapshot.error}'));
          }
          final empleados = snapshot.data ?? [];
          return ListView.builder(
            itemCount: empleados.length,
            itemBuilder: (context, index) {
              return EmpleadoTile(empleado: empleados[index]);
            },
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          Navigator.push(
            context,
            MaterialPageRoute(builder: (context) => const EmpleadoForm()),
          );
        },
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

**Widget para Cada Empleado en la Lista (`lib/widgets/empleado_tile.dart`)**

```dart
import 'package:flutter/material.dart';
import 'package:intl/intl.dart';
import 'package:crud_empleados/models/empleado.dart';
import 'package:crud_empleados/services/firestore_service.dart';
import 'package:crud_empleados/screens/empleado_form.dart';

class EmpleadoTile extends StatelessWidget {
  final Empleado empleado;
  final FirestoreService _firestoreService = FirestoreService();

  EmpleadoTile({super.key, required this.empleado});

  @override
  Widget build(BuildContext context) {
    return ListTile(
      title: Text(empleado.nombre),
      subtitle: Text(
        'Nacimiento: ${DateFormat('dd/MM/yyyy').format(empleado.fechaNacimiento)} - Salario: \$${empleado.salario.toStringAsFixed(2)}',
      ),
      trailing: Row(
        mainAxisSize: MainAxisSize.min,
        children: [
          IconButton(
            icon: const Icon(Icons.edit),
            onPressed: () {
              Navigator.push(
                context,
                MaterialPageRoute(
                  builder: (context) => EmpleadoForm(empleado: empleado),
                ),
              );
            },
          ),
          IconButton(
            icon: const Icon(Icons.delete),
            onPressed: () {
              showDialog(
                context: context,
                builder: (context) => AlertDialog(
                  title: const Text('Confirmar eliminación'),
                  content: Text('¿Estás seguro de eliminar a ${empleado.nombre}?'),
                  actions: [
                    TextButton(
                      onPressed: () => Navigator.pop(context),
                      child: const Text('Cancelar'),
                    ),
                    TextButton(
                      onPressed: () async {
                        try {
                          await _firestoreService.deleteEmpleado(empleado.id);
                          if (!context.mounted) return;
                          Navigator.pop(context); // Cierra el diálogo
                        } catch (e) {
                          if (!context.mounted) return;
                          ScaffoldMessenger.of(context).showSnackBar(
                            SnackBar(content: Text('Error al eliminar: $e')),
                          );
                        }
                      },
                      child: const Text('Eliminar'),
                    ),
                  ],
                ),
              );
            },
          ),
        ],
      ),
    );
  }
}
```

**Formulario para Crear/Editar (`lib/screens/empleado_form.dart`)**

```dart
import 'package:flutter/material.dart';
import 'package:intl/intl.dart';
import 'package:crud_empleados/models/empleado.dart';
import 'package:crud_empleados/services/firestore_service.dart';

class EmpleadoForm extends StatefulWidget {
  final Empleado? empleado;

  const EmpleadoForm({super.key, this.empleado});

  @override
  State<EmpleadoForm> createState() => _EmpleadoFormState();
}

class _EmpleadoFormState extends State<EmpleadoForm> {
  final _formKey = GlobalKey<FormState>();
  final FirestoreService _firestoreService = FirestoreService();
  late TextEditingController _nombreController;
  late TextEditingController _fechaNacimientoController;
  late TextEditingController _salarioController;
  DateTime? _fechaNacimiento;

  @override
  void initState() {
    super.initState();
    _nombreController = TextEditingController(text: widget.empleado?.nombre ?? '');
    _fechaNacimiento = widget.empleado?.fechaNacimiento;
    _fechaNacimientoController = TextEditingController(
      text: _fechaNacimiento != null
          ? DateFormat('dd/MM/yyyy').format(_fechaNacimiento!)
          : '',
    );
    _salarioController = TextEditingController(
      text: widget.empleado?.salario.toString() ?? '',
    );
  }

  @override
  void dispose() {
    _nombreController.dispose();
    _fechaNacimientoController.dispose();
    _salarioController.dispose();
    super.dispose();
  }

  Future<void> _selectDate(BuildContext context) async {
    final DateTime? picked = await showDatePicker(
      context: context,
      initialDate: _fechaNacimiento ?? DateTime.now(),
      firstDate: DateTime(1900),
      lastDate: DateTime.now(),
    );
    if (picked != null && picked != _fechaNacimiento) {
      setState(() {
        _fechaNacimiento = picked;
        _fechaNacimientoController.text =
            DateFormat('dd/MM/yyyy').format(_fechaNacimiento!);
      });
    }
  }

  Future<void> _saveEmpleado() async {
    if (_formKey.currentState!.validate()) {
      final empleado = Empleado(
        id: widget.empleado?.id ?? '',
        nombre: _nombreController.text,
        fechaNacimiento: _fechaNacimiento!,
        salario: double.parse(_salarioController.text),
      );

      try {
        if (widget.empleado == null) {
          await _firestoreService.addEmpleado(empleado);
        } else {
          await _firestoreService.updateEmpleado(empleado);
        }
        if (!mounted) return;
        Navigator.pop(context);
      } catch (e) {
        if (!mounted) return;
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error al guardar: $e')),
        );
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(widget.empleado == null ? 'Nuevo Empleado' : 'Editar Empleado'),
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Form(
          key: _formKey,
          child: Column(
            children: [
              TextFormField(
                controller: _nombreController,
                decoration: const InputDecoration(labelText: 'Nombre'),
                validator: (value) {
                  if (value == null || value.isEmpty) {
                    return 'Por favor ingresa un nombre';
                  }
                  return null;
                },
              ),
              TextFormField(
                controller: _fechaNacimientoController,
                decoration: const InputDecoration(
                  labelText: 'Fecha de Nacimiento',
                  suffixIcon: Icon(Icons.calendar_today),
                ),
                readOnly: true,
                onTap: () => _selectDate(context),
                validator: (value) {
                  if (value == null || value.isEmpty) {
                    return 'Por favor selecciona una fecha';
                  }
                  return null;
                },
              ),
              TextFormField(
                controller: _salarioController,
                decoration: const InputDecoration(labelText: 'Salario'),
                keyboardType: TextInputType.number,
                validator: (value) {
                  if (value == null || value.isEmpty) {
                    return 'Por favor ingresa un salario';
                  }
                  if (double.tryParse(value) == null) {
                    return 'Por favor ingresa un número válido';
                  }
                  return null;
                },
              ),
              const SizedBox(height: 20),
              ElevatedButton(
                onPressed: _saveEmpleado,
                child: const Text('Guardar Empleado'),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

### ▶️ Ejecución del Proyecto

Con todo el código en su lugar, ahora puedes ejecutar la aplicación con el comando `flutter run`. ¡Tu aplicación CRUD de empleados con Flutter y Firebase debería estar funcionando!

### 🚀 Próximos Pasos con Antigravity

Con la estructura del proyecto y los archivos de configuración de Antigravity en su lugar, puedes empezar a usar los agentes.

*   **Para crear un nuevo módulo:** Simplemente abre Antigravity y ejecuta un comando como `/build-employee-crud`. El agente, guiado por el flujo de trabajo que definiste, comenzará a crear los archivos y el código.
*   **Para modificar el código:** Puedes pedirle a un agente que "Refactorice el `FirestoreService` para que sea más eficiente" o "Agregue una nueva pantalla de detalle de empleado". El agente usará las reglas y habilidades para hacerlo de manera consistente.
*   **Para automatizar pruebas:** Puedes crear un flujo de trabajo `/test-employee-crud` que ejecute pruebas unitarias y de integración.

Este enfoque te permite pasar de ser un programador que escribe código línea por línea a un **orquestador de agentes** que construyen software a partir de objetivos de alto nivel.

Si te surge alguna duda en algún paso, puedes consultar la documentación oficial de Flutter y Firebase, o volver a preguntarme.
