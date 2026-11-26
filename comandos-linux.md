# Guía de comandos y ejercicios Linux

> Realiza estas prácticas en una máquina virtual o ambiente de laboratorio. Ten cuidado con los comandos de eliminación y verifica la ruta actual antes de ejecutarlos.

## 1. Ubicación y navegación
| Comando | Función |
|---|---|
| `pwd` | Mostrar directorio actual |
| `ls -la` | Listar archivos, incluidos ocultos, con detalles |
| `cd /ruta` | Cambiar de directorio |
| `cd ..` | Subir un nivel |

## 2. Archivos y directorios
| Comando | Función |
|---|---|
| `mkdir practica` | Crear directorio |
| `touch notas.txt` | Crear archivo vacío |
| `cp notas.txt copia.txt` | Copiar archivo |
| `mv copia.txt respaldo.txt` | Renombrar o mover |
| `cat notas.txt` | Mostrar contenido |
| `nano notas.txt` | Editar archivo en terminal |

## 3. Información del sistema y procesos
```bash
uname -a
whoami
date
ps aux
top
df -h
free -h
```

## 4. Usuarios y permisos (ejemplos)
```bash
sudo adduser alumno_lab
sudo groupadd grupo_practica
sudo usermod -aG grupo_practica alumno_lab
ls -l
chmod 640 notas.txt
```
No ejecutes cambios de cuentas o permisos en un equipo de producción sin autorización.

## 5. Ejercicios
1. Crea un directorio llamado `laboratorio`.
2. Dentro crea `registro.txt` y escribe tres líneas de notas.
3. Copia el archivo como `registro_copia.txt`.
4. Muestra los permisos con `ls -l`.
5. Cambia los permisos del original a `640` y explica el significado.
6. Ejecuta `df -h` y `free -h`; anota qué información presenta cada comando.

## Registro de resultados
- Fecha de práctica: [Completar]
- Distribución y versión: [Completar]
- Dificultades: [Completar]
- Conclusiones: [Completar]
