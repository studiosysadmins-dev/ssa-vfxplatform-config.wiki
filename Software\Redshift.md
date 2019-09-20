##### Redshift
1. Copy Redshift/{bin, Data, Logic, LowDiscrepancySequences, Shaders, Tools} to <Network Plugin Root>/core
2. Copy Redshift/Plugins/Maya/Common/{icons, scripts} to <Network Plugin Root>
3. Copy Redshift/Plugins/Maya/Common/RendererDesc to <Network Plugin Root>/bin
4. Copy Redshift/Plugins/Maya/<maya_version>/nt-x86-64/* to <Network Plugin Root>/plug-ins
5. Copy Redshift/bin/*.dll to <Network Plugin Root>/plug-ins

#### Environment Variables
* REDSHIFT_COREDATAPATH = <Network Plugin Root>/core
* REDSHIFT_PLUG_IN_PATH = <Network Plugin Root>/plug-ins
* REDSHIFT_SCRIPT_PATH = <Network Plugin Root>/scripts
* REDSHIFT_XBMLANGPATH = <Network Plugin Root>/icons
* REDSHIFT_RENDER_DESC_PATH = <Network Plugin Root>/bin/rendererDesc
* REDSHIFT_CUSTOM_TEMPLATE_PATH = <Network Plugin Root>/scripts/NETemplates
* REDSHIFT_MAYAEXTENSIONSPATH := <Network Plugin Root>/plug-ins/extensions
* REDSHIFT_PROCEDURALSPATH := <Network Plugin Root>/core/Procedurals
* PYTHONPATH += <Network Plugin Root>/scripts
* MAYA_RENDER_DESC_PATH += <Network Plugin Root>/bin/rendererDesc
* MAYA_CUSTOM_TEMPLATE_PATH += <Network Plugin Root>/scripts/NETemplates
* PATH += <Network Plugin Root>/plug-ins
* redshift_LICENSE = 'port@licserver'
* MAYA_RENDER_DESC_PATH += <Network Plugin Root>/bin/rendererDesc

