<html>
<body>
<!--StartFragment-->
APP_SQLSRV_HOST | tcp:your_sql_server.database.windows.net,1433
-- | --
APP_SQLSRV_NAME | your_sql_database_name (packaged setup scripts use legcrm1)
APP_SQLSRV_PSWD | your_sql_password
APP_SQLSRV_UID | SQL userid
CRM_NAME | your_site_title
MAX_FILE_SIZE | 40000000
MAX_MESSAGE_SIZE | 2000000
memory_limit | 128M
MICROSOFT_PROVIDER_AUTHENTICATION_SECRET | get_from_environment_settings
NONCE_KEY | Long random STring
OVERRIDE_ACTIVITY_TYPES | Example: [{"value":"CH","label":"Check"},{"value":"ST","label":"Stripe"},{"value":"AB","label":"ActBlue"},{"value":"CC","label":"Square Register"},{"value":"HC","label":"Historical Contribution"},{"value":"OC","label":"OCPF Downloaded Record"},{"value":"0","label":"eMail"},{"value":"1","label":"Call"},{"value":"4","label":"Letter In"},{"value":"MO","label":"Member Of"}]
OVERRIDE_FINANCIAL_ACTIVITY_TYPES | Example: ["CH","ST","AB","CC","HC","OC"]
SITE_DOMAIN | your_site_domain
STYLE_OVERRIDES | example: body {background:white};
TIME_ZONE | America/New_York
WEBSITE_AUTH_AAD_ALLOWED_TENANTS | get_from_environment settings
WEBSITE_SKIP_RUNNING_KUDUAGENT | false
WIC_GEOCODIO_API_KEY | xxxxxxxxx
WIC_GOOGLE_MAPS_API_KEY | your google maps api key
WIC_USER_NAME_FOR_POSTAL_ADDRESS_INTERFACE | your post office interface key
WP_ISSUES_CRM_MAP_DATA_CREDIT | example: Boundary Layers from MassGIS converted using Cartographica and mygeodata.cloud.
WP_ISSUES_CRM_MAP_DATA_LAYERS | example: [{"layerId":"senate","layerTitle":"Senate Districts","layerURL":"https://your_senatedistricts.geojson","link":"URL","featureTitle":"SENATOR","legend":"SEN_DIST","strokeColor":"#0000ff","strokeWeight":3,"strokeOpacity":0.2},{"layerId":"house","layerTitle":"House Districts","layerURL":"https://your_housedistrict.geojson","link":"URL","featureTitle":"REP","legend":"REP_DIST","strokeColor":"#ff0000","strokeWeight":2,"strokeOpacity":0.5},{"layerId":"muni","layerTitle":"Municipalities","layerURL":"https://your_municipalities.geojson","link":false,"featureTitle":"TOWN","legend":"POP2010","strokeColor":"#444","strokeWeight":4,"strokeOpacity":0.2}]
WP_ISSUES_CRM_MESSAGE_MAX_SINGLE_SEND | 1000

<!--EndFragment-->
</body>
</html>APP_SQLSRV_HOST	tcp:your_sql_server.database.windows.net,1433
APP_SQLSRV_NAME	your_sql_database_name (packaged setup scripts use legcrm1)
APP_SQLSRV_PSWD	your_sql_password
APP_SQLSRV_UID	SQL userid
CRM_NAME	your_site_title
MAX_FILE_SIZE	40000000
MAX_MESSAGE_SIZE	2000000
memory_limit	128M
MICROSOFT_PROVIDER_AUTHENTICATION_SECRET	get_from_environment_settings
NONCE_KEY	Long random STring
OVERRIDE_ACTIVITY_TYPES	Example: [{"value":"CH","label":"Check"},{"value":"ST","label":"Stripe"},{"value":"AB","label":"ActBlue"},{"value":"CC","label":"Square Register"},{"value":"HC","label":"Historical Contribution"},{"value":"OC","label":"OCPF Downloaded Record"},{"value":"0","label":"eMail"},{"value":"1","label":"Call"},{"value":"4","label":"Letter In"},{"value":"MO","label":"Member Of"}]
OVERRIDE_FINANCIAL_ACTIVITY_TYPES	Example: ["CH","ST","AB","CC","HC","OC"]
SITE_DOMAIN	your_site_domain
STYLE_OVERRIDES	example: body {background:white};
TIME_ZONE	America/New_York
WEBSITE_AUTH_AAD_ALLOWED_TENANTS	get_from_environment settings
WEBSITE_SKIP_RUNNING_KUDUAGENT	false
WIC_GEOCODIO_API_KEY	xxxxxxxxx
WIC_GOOGLE_MAPS_API_KEY	your google maps api key
WIC_USER_NAME_FOR_POSTAL_ADDRESS_INTERFACE	your post office interface key
WP_ISSUES_CRM_MAP_DATA_CREDIT	example: Boundary Layers from [MassGIS](https://www.mass.gov/orgs/massgis-bureau-of-geographic-information) converted using [Cartographica](https://www.macgis.com/) and [mygeodata.cloud](https://mygeodata.cloud/).
WP_ISSUES_CRM_MAP_DATA_LAYERS	example: [{"layerId":"senate","layerTitle":"Senate Districts","layerURL":"https://your_senatedistricts.geojson","link":"URL","featureTitle":"SENATOR","legend":"SEN_DIST","strokeColor":"#0000ff","strokeWeight":3,"strokeOpacity":0.2},{"layerId":"house","layerTitle":"House Districts","layerURL":"https://your_housedistrict.geojson","link":"URL","featureTitle":"REP","legend":"REP_DIST","strokeColor":"#ff0000","strokeWeight":2,"strokeOpacity":0.5},{"layerId":"muni","layerTitle":"Municipalities","layerURL":"https://your_municipalities.geojson","link":false,"featureTitle":"TOWN","legend":"POP2010","strokeColor":"#444","strokeWeight":4,"strokeOpacity":0.2}]
WP_ISSUES_CRM_MESSAGE_MAX_SINGLE_SEND	1000