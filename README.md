# ModuloAnsible
En este repositorio se guardan los archivos de la práctica final de Ansible. <br>
¡IMPORTANTE! Todos los playbooks deben ser ejecutados desde el directorio raiz, es decir, el directorio dónde están tanto ansible.cfg como inventory.

## 📁 Directorio principal (`ModuloAnsible`)
- ansible.cfg: En este archivo se almacena toda la configuración del proyecto, en este caso, la dirección del inventario y los privilegios dados.
- inventory: En este archivo se almacena la información de las máquinas objetivo
- parte1: En esta carpeta se encuentra todo el código relacionado con la primera parte del proyecto
- parte2: En esta carpeta se encuentra todo el código relacionado con la segunda parte del proyecto

### 📂 parte1/
- users.yml → Playbook de creación de usuarios.
- verify_user.yml → Verificación de la creación de un usuario. Solo verificación.

### 📂 parte2/
- site.yml → Playbook principal que ejecuta todo.
- dev_deploy.yml → Despliegue de httpd, con el cambio de plantilla y de configuración.
- get_web_content.yml → Obtención del contenido web desplegado gracias al anterior playbook.
- files/ → Aquí se guardará el log de errores al obtener el contenido de la web si los hubiera, así como la página de inicio para el servidor httpd.
- templates/ → Plantilla Jinja2 con la configuración para el servidor httpd.
