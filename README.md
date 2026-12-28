# EM & ASOCIADOS | Bienes Raíces

Proyecto Flutter Web para el catálogo inmobiliario de EM & ASOCIADOS.

## Estado

Este repositorio contiene la fuente original del catálogo Flutter y sus recursos visuales en `EM_Flutter_Fuente.zip`. Aún no constituye una aplicación desplegada ni un backend operativo.

Descomprimir el archivo en la raíz de un directorio de trabajo y ejecutar:

```sh
flutter pub get
flutter analyze
flutter build web --release --base-href /em-asociados/
```

La versión original consume una API PHP y enlaza a la gestión PHP existente. La migración a Supabase debe sustituir esas dependencias antes de declarar la aplicación funcional en GitHub Pages.

## Migración pendiente

- Mantener diseño, catálogo, filtros, detalle de inmuebles, mapa y contacto.
- Supabase Auth y autorización por rol para clientes, asesores y administración.
- Base PostgreSQL con políticas RLS, gestión de categorías e inmuebles, fotografías, solicitudes, favoritos, actividad y configuración.
- Almacenamiento con acceso controlado; nunca publicar fotos privadas ni datos de clientes.
- Configurar únicamente URL y clave pública de Supabase en Flutter; mantener secretos en servidor.
- Probar rutas, permisos y operaciones antes de habilitar publicación.

No se han incluido credenciales, bases de datos, configuración privada ni archivos de usuarios. El proyecto PHP original se conserva fuera de este repositorio.
