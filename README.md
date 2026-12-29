# Álvaro Racca

Desarrollador backend en sector público y educación: Gobierno de la Provincia de Santa Fe e IES Santa Fe, Argentina.<br>
Construyo sistemas institucionales con PHP y Symfony.

## Sistemas en producción

Código privado, institucional. Los tres funcionan conectados en el IES Santa Fe, instituto de educación superior.

| Sistema | Qué resuelve | Hoy |
|---|---|---|
| **Gestión académica** | La vida académica completa, de la inscripción al egreso. Reemplazó al sistema anterior, con migración de datos incluida. | Más de 900 usuarios, 8 carreras y 170.000 registros académicos |
| **IES Connect** | Una sola cuenta y un menú para entrar a todos los sistemas, con OAuth 2.0 y OpenID Connect. | Más de 900 cuentas activas |
| **Moodle IES** | Aulas virtuales sobre Moodle, con plugins propios: crea los cursos y matricula según los datos de gestión. | Más de 470 cursos y 7.000 matrículas |

```mermaid
flowchart LR
    ID["IES Connect<br>una sola cuenta"]
    G["Gestión académica"]
    C["Moodle IES"]
    ID -->|inicio de sesión| G
    ID -->|inicio de sesión| C
    G -->|cursos y matrículas| C
```

Algunas piezas que resolví en el camino:

- Un lector de planillas en papel que corre en el navegador: reconoce notas y asistencias marcadas a mano y separa las dudosas para que las revise una persona.
- El pase de año de todas las carreras en una sola operación, con control de correlativas y egresos.
- Más de 900 tests automatizados que cuidan las reglas académicas.

## En el Gobierno de Santa Fe

Trabajo en el Servicio de Catastro e Información Territorial (SCIT), en equipo, sobre una plataforma de trámites catastrales en línea y los sistemas internos con los que se gestionan. Encabecé su migración de una sola aplicación a un portal y una API separados, desarrollé un trámite completo, digitalicé un formulario y el cierre de trámites, y armé el plan para migrar dos sistemas heredados.

## Stack

- **Backend:** PHP 8.4 y 8.1, Symfony 7.4 y 6.4, Doctrine ORM, APIs REST
- **Identidad:** OAuth 2.0, OpenID Connect
- **Datos:** MariaDB, MySQL, PostgreSQL, Oracle
- **Frontend:** Twig, Bootstrap 5, JavaScript
- **Plataformas:** Moodle (plugins y tema propios)
- **Herramientas:** Docker, Linux, Git, PHPUnit, Claude Code

## Contacto

[LinkedIn](https://www.linkedin.com/in/alvaro-racca/) · [alvaroracca@gmail.com](mailto:alvaroracca@gmail.com)
