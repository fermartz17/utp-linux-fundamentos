# Guía de comandos y ejercicios Linux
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
