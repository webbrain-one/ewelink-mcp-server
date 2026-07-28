# eWeLink MCP Server

Un servidor de Model Context Protocol (MCP) que proporciona integración con la API de eWeLink.

## Requisitos
- Node.js v18 o superior
- Cuenta de desarrollador de eWeLink

### 1. Crear cuenta de desarrollador de eWeLink
1. Visite el [eWeLink Developer Center](https://dev.ewelink.cc) e inicie sesión.

2. Envíe la información requerida.

3. En la página de Consola, cree una App y complete la URL de redireccionamiento como se muestra a continuación.
<img alt="Create App" src="./images/create_app.png"></a>

4. Finalmente, podrá obtener el APPID y el APP SECRET.
<img alt="App List" src="./images/app_list.png"></a>
<img alt="View App" src="./images/view_app.png"></a>

Para más información, visite la [DeveloperGuide](https://coolkit-technologies.github.io/eWeLink-API/#/en/DeveloperGuideV2).

### 2. Inicio de sesión
```bash
npx -y @991glasses/ewelink-mcp-server login
# Siga las instrucciones para ingresar:
# - Su APPID
# - APP SECRET
# - Ingrese su cuenta de eWeLink en la página de inicio de sesión emergente
```

### 3. Configurar el servidor MCP
```json
{
  "mcpServers": {
    "ewelink-mcp-server": {
      "command": "npx",
      "args": [
        "-y",
        "@991glasses/ewelink-mcp-server"
      ]
    }
  }
}
```

## Licencia
Este servidor MCP está licenciado bajo la Licencia MIT. Esto significa que es libre de usar, modificar y distribuir el software, sujeto a los términos y condiciones de la Licencia MIT. Para más detalles, consulte el archivo LICENSE en el repositorio del proyecto.
