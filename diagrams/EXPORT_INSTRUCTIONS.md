Exportar diagramas Mermaid a PNG

Opciones:

1) Usando `mermaid-cli` (local)

```bash
# Instalar mermaid-cli globalmente
npm install -g @mermaid-js/mermaid-cli

# Exportar a PNG
mmdc -i diagrams/flow_create_task.mmd -o diagrams/flow_create_task.png
mmdc -i diagrams/navigation_flow.mmd -o diagrams/navigation_flow.png
mmdc -i diagrams/wireframes.mmd -o diagrams/wireframes.png
```

2) Usando https://mermaid.live/
- Abre https://mermaid.live/
- Pega el contenido del archivo `.mmd` en el editor izquierdo
- Pulsa "Export" → PNG

3) Usando la extensión VS Code: "Markdown Preview Mermaid Support" o similares
- Abre el archivo `.mmd` o un `.md` con el bloque ```mermaid
- Previsualiza y exporta como imagen si la extensión lo permite

Notas:
- Si necesitas que genere los PNG aquí, indícame y puedo intentar ejecutar `npm install` y `mmdc` en el entorno (puede tardar y requiere permisos para instalar paquetes globales).