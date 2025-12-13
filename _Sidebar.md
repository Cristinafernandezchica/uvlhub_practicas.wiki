<!-- _sidebar.md -->
<div align="center">

# 🍺 **Cerveza Hub 1**
*Documentación del Proyecto*

[![Aplicación desplegada](https://img.shields.io/badge/Alhambra1925-blue)](https://cerveza-hub-latest.onrender.com/)
[![Preproducción](https://img.shields.io/badge/preproducción-primary)](https://cerveza-hub-1.onrender.com/)
[![Imagen Docker](https://img.shields.io/badge/docker-orange)](https://hub.docker.com/r/ivamirbal/cerveza-hub/tags)


</div>

---

<details>
<summary>🏠 Inicio</summary>

- [Bienvenida](Home#bienvenida)
- [Miembros del equipo](Home#miembros-del-equipo)
- [Links de interés](Home#links-de-interés)

</details>

<details>
<summary>📄 Documento del Proyecto</summary>

- [Indicadores del proyecto](Documento-del-proyecto#1-indicadores-del-proyecto)
- [Integración con otros equipos](Documento-del-proyecto#2-integración-con-otros-equipos)
- [Resumen ejecutivo](Documento-del-proyecto#3-resumen-ejecutivo)
- [Descripción del sistema](Documento-del-proyecto#4-descripción-del-sistema)
   - [Metodología](Documento-del-proyecto#41-metodología)
   - [Políticas del equipo](Documento-del-proyecto#42-políticas-del-equipo)
      - [Política de Issues](Documento-del-proyecto#421-política-de-issues)
        - [Incidencia técnica](Documento-del-proyecto#incidencia-técnica)
        - [Solicitud de cambio](Documento-del-proyecto#solicitud-de-cambio)
        - [Issue interna](Documento-del-proyecto#issue-interna)
        - [Consulta general](Documento-del-proyecto#consulta-general)
     - [Política de ramas](Documento-del-proyecto#422-política-de-ramas)
        - [Ramas principales](Documento-del-proyecto#ramas-principales)
        - [Ramas de funcionalidad](Documento-del-proyecto#ramas-de-funcionalidad)
     - [Política de commits](Documento-del-proyecto#423-política-de-commits)
        - [Estructura de los commits](Documento-del-proyecto#estructura-de-los-commits)
        - [Tipos de commits](Documento-del-proyecto#tipos-de-commits)
   - [Relación con los subsistemas](Documento-del-proyecto#43-relación-con-los-subsistemas)
   - [Cambios realizados](Documento-del-proyecto#44-cambios-realizados)
- [Visión global del proceso](Documento-del-proyecto#visión-global-del-proceso-de-desarrollo)
- [Entorno de desarrollo](Documento-del-proyecto#entorno-de-desarrollo)
- [Ejercicio de propuesta de cambio](Documento-del-proyecto#ejercicio-de-propuesta-de-cambio)
- [Conclusiones y trabajo futuro](Documento-del-proyecto#conclusiones-y-trabajo-futuro)

</details>

<details>
<summary>📓 Diario del Equipo</summary>

- [Miembros del grupo](Diario-del-equipo#miembros-del-grupo)
- [Resumen de reuniones](Diario-del-equipo#resumen-de-total-de-reuniones-empleadas-en-el-equipo)
- [Actas de acuerdos importantes](Diario-del-equipo#actas-de-acuerdos-de-las-reuniones-en-las-que-se-tomaron-decisiones-importantes)
  - [📄 ACTA 2025-01](Diario-del-equipo#acta-2025-01)
  - [📄 ACTA 2025-02](Diario-del-equipo#acta-2025-02)
  - [📄 ACTA 2025-03](Diario-del-equipo#acta-2025-03)
  - [📄 ACTA 2025-04](Diario-del-equipo#acta-2025-04)
  - [📄 ACTA 2025-05](Diario-del-equipo#acta-2025-05)

</details>

</details>

</details>

<details> <!-- Nivel 1: Sección principal -->
<summary><strong>⚙️ INFRAESTRUCTURA & DESPLIEGUE</strong></summary>

<details> <!-- Nivel 2: Docker (dentro de Infraestructura) -->
<summary>🐳 Configuración Docker</summary>

- [📋 Resumen de configuración](Configuración-de-contenedores-docker#resumen-de-configuración-para-despliegue-local-con-docker)
- [⚙️ 1. Configuración del archivo .env](Configuración-de-contenedores-docker#1-configuración-del-archivo-envdockerexample)
- [🔧 2. Creación y levantamiento](Configuración-de-contenedores-docker#2-creación-y-levantamiento-de-contenedores)
  - [📦 Crear contenedores](Configuración-de-contenedores-docker#crear-los-contenedores)
  - [🚀 Levantar contenedores](Configuración-de-contenedores-docker#levantar-los-contenedores)
- [🌐 3. Acceso a la aplicación](Configuración-de-contenedores-docker#3-acceso-a-la-aplicación-en-local)

</details>

<details>
<summary>💻 Configuración Vagrant</summary>

- [📋 Resumen de configuración](Configuración-de-máquina-virtual-Vagrant#resumen-de-configuración-y-despliegue-local-con-vagrant)
- [🔧 1. Preparación del entorno](Configuración-de-máquina-virtual-Vagrant#1-preparación-del-entorno-local)
  - [⚙️ 1.1 Configuración .env](Configuración-de-máquina-virtual-Vagrant#11-configuración-del-archivo-env)
- [🖥️ 2. Creación de VM](Configuración-de-máquina-virtual-Vagrant#2-creación-y-aprovisionamiento-de-la-vm)
  - [🚀 2.1 Levantar VM](Configuración-de-máquina-virtual-Vagrant#21-levantar-y-aprovisionar-la-vm)
  - [🔄 2.2 Reaprovisionamiento](Configuración-de-máquina-virtual-Vagrant#22-reaprovisionamiento)
- [⚠️ 3. Solución de errores](Configuración-de-máquina-virtual-Vagrant#3-solución-de-errores-críticos-del-host-vmxkvm)
- [🔁 4. Reintentar comando](Configuración-de-máquina-virtual-Vagrant#3-reintentar-el-comando-vagrant)
- [🌐 5. Acceso a la aplicación](Configuración-de-máquina-virtual-Vagrant#4-acceso-a-la-aplicación-en-local)

</details>

<details>
<summary>🔧 Hook de Commits</summary>

- [⚙️ Configuración general](Configuración-del-hook-de-commits)
- [🔍 Detalles de implementación](Configuración-del-hook-de-commits#detalles-de-implementación)

</details>

</details>

<details>
<summary><strong>🔄 CI/CD & RELEASES</strong></summary>

<details>
<summary>⚡ CI CD</summary>

- [🔧 Configuración general](CI-CD)
- [🔄 Workflows principales](CI-CD#workflows-principales)
- [🧪 Integración continua](CI-CD#integración-continua)

</details>

<details>
<summary>🏷️ Workflow Release and Tag</summary>

- [🚀 Funcionamiento](Workflow-Release-and-Tag#funcionamiento)
- [🔧 Trigger del workflow](Workflow-Release-and-Tag#trigger-del-workflow)
- [📦 Versionado](Workflow-Release-and-Tag#versionado)

</details>

</details>

<details>
<summary><strong>🧪 TESTING & CALIDAD</strong></summary>

<details>
<summary>✅ Tests Realizados</summary>

- [👤 Cristina Fernández Chica](Tests-realizados-por-el-equipo#cristina-fernández-chica)
- [👤 Ángel Amo Sánchez](Tests-realizados-por-el-equipo#ángel-amo-sánchez)
- [📊 Resumen de pruebas](Tests-realizados-por-el-equipo#resumen-de-pruebas)
- [🎯 Cobertura de tests](Tests-realizados-por-el-equipo#cobertura-de-tests)

</details>

</details>

---

<details>
<summary><strong>🚀 ACCESOS RÁPIDOS POR ROL</strong></summary>

<details>
<summary>👤 Nuevos miembros</summary>

1. [🏠 Home](Home)
2. [📄 Documento del proyecto](Documento-del-proyecto)
3. [🐳 Configuración Docker](Configuración-de-contenedores-docker)
4. [📓 Diario del equipo](Diario-del-equipo)

</details>

<details>
<summary>👨💻 Desarrolladores</summary>

1. [⚡ CI CD](CI-CD)
2. [🔧 Hook de commits](Configuración-del-hook-de-commits)
3. [💻 Configuración Vagrant](Configuración-de-máquina-virtual-Vagrant)
4. [✅ Tests realizados](Tests-realizados-por-el-equipo)

</details>

<details>
<summary>👔 Responsables de release</summary>

1. [🏷️ Workflow Release](Workflow-Release-and-Tag)
2. [🐳 Configuración Docker](Configuración-de-contenedores-docker)
3. [📊 Tests realizados](Tests-realizados-por-el-equipo)

</details>

</details>

---

<div align="center">
<small>
📅 Última actualización: $(date) | 
📞 [Reportar problema](https://github.com/tu-usuario/cerveza-hub/issues)
</small>
</div>