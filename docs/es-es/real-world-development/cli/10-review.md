---
title: "Lección 10 - Conclusiones y siguientes pasos"
description: "Repasa el flujo de trabajo de Copilot CLI, las dos pull requests, las personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI en un flujo de trabajo continuo para Tailspin Toys. Has:

- preparado un Codespace, instalado Copilot CLI, explorado el proyecto y encontrado la incidencia de filtrado precargada;
- añadido valoraciones con estrellas, revisado el resultado en un navegador reenviado y combinado manualmente tu primera pull request (PR);
- empezado por la incidencia de filtrado, definido el enfoque en modo Plan, implementado la funcionalidad en modo Autopilot y revisado el resultado en modo Interactive;
- orientado al agente con instrucciones personalizadas, personalizado la aptitud existente `quality-checks` y utilizado esa aptitud para ejecutar las pruebas unitarias, el lint y la comprobación de tipos;
- añadido el servidor Model Context Protocol (MCP) de Playwright y utilizado la herramienta para explorar el filtrado en un navegador real;
- creado y seleccionado un agente personalizado de control de calidad para evaluar los requisitos, la cobertura, los resultados de la aptitud y las pruebas en el navegador;
- revisado todos los cambios de filtrado y autorizado a Agent Merge a combinar la PR;
- explorado comandos de barra para gestionar el contexto y los modelos, compartir sesiones y delegar tareas opcionalmente al agente en la nube.

## Lo que has publicado

El taller incluye dos hitos de PR, cada uno en su propia rama creada a partir de `main` actualizado:

1. **Valoraciones con estrellas:** mostrar el valor existente de `starRating` y un estado explícito para las valoraciones ausentes en las tarjetas de juegos.
2. **Filtrado y flujo de trabajo de calidad:** implementar el filtrado, actualizar las instrucciones y aplicarlas a la funcionalidad, personalizar el informe de `quality-checks`, crear un perfil de control de calidad e incluir las pruebas asociadas.

Desde la planificación del filtrado hasta la creación de su PR, has utilizado la misma conversación y rama. Hemos agrupado ese trabajo en una sola PR para agilizar el taller.

## Distintos tipos de validación

Has comprobado el código de varias maneras: con pruebas automatizadas, examinando el sitio en el navegador y dejando que Copilot lo explore mediante MCP. La aptitud `quality-checks` ha ejecutado las pruebas unitarias, el lint y la comprobación de tipos, y ha incluido los resultados en el nuevo formato. El agente de control de calidad reunió esos resultados con una revisión de los requisitos y de la cobertura antes de abrir la PR.

Las pruebas nuevas deben corregir carencias reales; si el agente de control de calidad no necesita añadir pruebas, también puede ser correcto. Antes de autorizar la combinación, revisa el código y las pruebas, y vuelve a generar las pruebas que hayan quedado desactualizadas después de los cambios.

## Prácticas recomendadas

El contexto y las herramientas que proporcionas a Copilot influyen en su trabajo. En este taller has actualizado las instrucciones, personalizado una aptitud, creado un perfil de control de calidad y configurado un servidor MCP. Puedes reutilizar estas personalizaciones en otras conversaciones y adaptarlas a las necesidades del equipo. Las instrucciones establecen estándares, las aptitudes describen tareas repetibles, los agentes personalizados definen roles especializados y los servidores MCP conectan herramientas externas. Revisa los cambios y los resultados de las herramientas, no solo el resumen del agente.

Elige el **modo y el modelo** adecuados para cada tarea. Utiliza **Plan** para definir un enfoque antes de programar, **Interactive** para mantenerte al tanto de los cambios acotados y **Autopilot** para las tareas con un alcance claro. Puedes elegir un modelo más rápido para las modificaciones rutinarias y uno más avanzado para el trabajo complejo.

El contexto sigue siendo tan importante como la infraestructura. Describir con claridad *qué* quieres crear, *por qué* y *cómo* influye de manera significativa en el resultado.

## Más funciones para explorar

Ya has completado el flujo de trabajo principal. Estas funciones de CLI también pueden resultarte útiles:

- `/review` para pedir al agente de revisión de código que analice los cambios;
- `/rubber-duck` para hablar sobre un problema y obtener otra perspectiva;
- `/fleet` para coordinar tareas independientes en paralelo;
- `/worktree` para aislar una tarea distinta;
- `/delegate` para enviar una tarea al agente en la nube de Copilot.

## Siguientes pasos

La mejor forma de mejorar con cualquier herramienta es seguir utilizándola. Úsala para código de producción, proyectos personales o esa pequeña aplicación que hace años que quieres desarrollar. Comparte con el equipo lo que aprendas y aprende de los demás. Y, como siempre, explora la documentación.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente en la nube de Copilot][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar pull requests con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
