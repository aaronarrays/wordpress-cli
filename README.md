# WordPress CLI - Local Development

CLI para crear y gestionar sitios WordPress locales de forma automática.

## Características

- Crear múltiples sitios WordPress locaux
- Base de datos automática (MySQL)
- Configuración de Apache automática
- Límite de upload configurable (4GB)
- Debug console en el navegador

## Requisitos

- Ubuntu/Debian
- Apache2
- MySQL
- PHP 8.x
- WordPress

## Instalación

```bash
# Dar permisos de ejecución
chmod +x wordpress

# Agregar al PATH (opcional)
sudo cp wordpress /usr/local/bin/wordpress
```

## Configuración de Sudo Sin Contraseña (recomendado)

```bash
echo "tu_usuario ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/tu_usuario
```

## Uso

```bash
# Ver ayuda
wordpress

# Crear nuevo sitio
wordpress new

# Crear múltiples sitios
wordpress multi

# Listar sitios
wordpress list

# Eliminar sitio
wordpress delete

# Aumentar límite de upload
wordpress upload
```

## Configuración

Por defecto:
- Usuario MySQL: kaizen
- Contraseña MySQL: Lavidaesbella.22
- Directorio: ~/Proyectos
- Upload: 4GB

Para cambiar credenciales, editá el archivo `wordpress`:

```python
db_user = "kaizen"
db_password = "Lavidaesbella.22"
```

## Acceso

Los sitios se crean en:
- `~/Proyectos/[nombre_del_proyecto]`
- `http://[nombre].local`

## Troubleshooting

### No conecta el sitio
Verificar que el dominio esté en /etc/hosts:
```bash
grep misitio.local /etc/hosts
```

### Error de permisos
Ejecutar:
```bash
sudo chown -R www-data:www-data ~/Proyectos/misitio
sudo chmod -R 775 ~/Proyectos/misitio
```

### Ver debug en navegador
Agregar `?debug_upload` a la URL:
```
http://misitio.local/?debug_upload
```

### Ver logs de Apache
```bash
tail -f /var/log/apache2/misitio_error.log
```

## Licencia

MIT