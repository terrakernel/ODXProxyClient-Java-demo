# odxproxy-java-demo
Java Demo of ODXProxy

If you use VSCode, add this into your .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "java",
      "name": "Run Main (with ODX env)",
      "request": "launch",
      "mainClass": "com.terrakernel.odx.Main",
      "projectName": "odxproxy-java-demo",
      "env": {
        "ODOO_BASE_URL": "odoo_url",
        "ODOO_DB": "db_name",
        "ODOO_API_KEY": "odoo_api_key",
        "ODX_API_KEY": "odx_api_key"
      }
    }
  ]
}
