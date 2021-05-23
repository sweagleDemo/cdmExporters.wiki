## description

Returns the full content of the snapshot without any filtering or modifications. It also includes the var system folder. 

## notes

None. 

## example script

the example script allows to create an exporter request, and collect the request response. The script requires 4 arguments which can either be provided as arguments on the command line, or entered interactively in run mode. 

1. the application name
2. the deployable name
3. the requested format (json, yaml, xml, ini, raw)
4. the exporter name

`./exportAllData.sh app-demo-1620729866 PRD json returnAllData`
