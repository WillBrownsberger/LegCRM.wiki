### These settings may be configured as environment variables in Azure->Settings->Environment variables, or may be hard coded in legcrm-config.php in the root directory. 
<table>
<tr><td>APP_SQLSRV_HOST</td><td>tcp:your_sql_server.database.windows.net,1433</td></tr>
<tr><td>APP_SQLSRV_NAME</td><td>your_sql_database_name (packaged setup scripts use legcrm1)</td></tr>
<tr><td>APP_SQLSRV_PSWD</td><td>your_sql_password</td></tr>
<tr><td>APP_SQLSRV_UID</td><td>SQL userid</td></tr>
<tr><td>CRM_NAME</td><td>your_site_title</td></tr>
<tr><td>MAX_FILE_SIZE</td><td>40000000</td></tr>
<tr><td>MAX_MESSAGE_SIZE</td><td>2000000</td></tr>
<tr><td>memory_limit</td><td>128M</td></tr>
<tr><td>NONCE_KEY</td><td>Long random STring</td></tr>
<tr><td>(optional) OVERRIDE_ACTIVITY_TYPES -- array in JSON</td><td>Example: [{"value":"CH","label":"Check"},{"value":"ST","label":"Stripe"},{"value":"AB","label":"ActBlue"},{"value":"CC","label":"Square Register"},{"value":"HC","label":"Historical Contribution"},{"value":"OC","label":"OCPF Downloaded Record"},{"value":"0","label":"eMail"},{"value":"1","label":"Call"},{"value":"4","label":"Letter In"},{"value":"MO","label":"Member Of"}]</td></tr>
<tr><td>(optional) OVERRIDE_FINANCIAL_ACTIVITY_TYPES -- array in JSON</td><td>Example: ["CH","ST","AB","CC","HC","OC"]</td></tr>
<tr><td>SITE_DOMAIN</td><td>your_site_domain</td></tr>
<tr><td>(optional) STYLE_OVERRIDES</td><td>example: body {background:white};</td></tr>
<tr><td>TIME_ZONE</td><td>America/New_York</td></tr>
<tr><td>(optional) WIC_GEOCODIO_API_KEY</td><td>your geocodio api key</td></tr>
<tr><td>(optional) WIC_GOOGLE_MAPS_API_KEY</td><td>your google maps api key</td></tr>
<tr><td>(optional) WIC_USER_NAME_FOR_POSTAL_ADDRESS_INTERFACE</td><td>your post office interface key</td></tr>
<tr><td>(optional) WP_ISSUES_CRM_MAP_DATA_CREDIT</td><td>example: Boundary Layers from <a href="https://www.mass.gov/orgs/massgis-bureau-of-geographic-information" target = "_blank">MassGIS</a> converted using <a href="https://www.macgis.com/" target="_blank">Cartographica</a> and <a href="https://mygeodata.cloud" target="_blank">mygeodata.cloud</a>.</td></tr>
<tr><td>(optional) WP_ISSUES_CRM_MAP_DATA_LAYERS</td><td>example: [{"layerId":"senate","layerTitle":"Senate Districts","layerURL":"https://your_senatedistricts.geojson","link":"URL","featureTitle":"SENATOR","legend":"SEN_DIST","strokeColor":"#0000ff","strokeWeight":3,"strokeOpacity":0.2},{"layerId":"house","layerTitle":"House Districts","layerURL":"https://your_housedistrict.geojson","link":"URL","featureTitle":"REP","legend":"REP_DIST","strokeColor":"#ff0000","strokeWeight":2,"strokeOpacity":0.5},{"layerId":"muni","layerTitle":"Municipalities","layerURL":"https://your_municipalities.geojson","link":false,"featureTitle":"TOWN","legend":"POP2010","strokeColor":"#444","strokeWeight":4,"strokeOpacity":0.2}]</td></tr>
<tr><td>WP_ISSUES_CRM_MESSAGE_MAX_SINGLE_SEND</td><td>1000</td></tr>
</table>