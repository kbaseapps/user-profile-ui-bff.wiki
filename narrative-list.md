# route('/narrative_list/<param_type>', methods=['GET'])
## get_narrative_list_route(param_type)

### Synopsis:

With one of following parameters: mine, shared, and public, it returns narratives with narrative detail.

### Reference Docs:

-   https://kbase.us/services/ws/docs/Workspace.html#typedefWorkspace.ObjectIdentity
-   https://github.com/kbaseapps/NarrativeService/blob/master/NarrativeService.spec

### API calls:

1. POST request to service wizard to get dynamic service URL
2. POST request to narrative service to get list of narratives
3. POST request to workspace service to get users have access to each narratives.
4. REPEAT step 1 - step 3 for each users (Public & Shared/Mine & Shared)

### Parameters:

- search parameter(string) in path
- token (string) in headers

```
headers: {
  Authorization: KBase session cookie in string
}
```

### Data wrangling:

-   Filter narratives( work space ) with "narrative_nice_name" and return the list
-   Each narrative last saved date is converted to the number of milliseconds since January 1, 1970, 00:00:00 UTC.

### Response:

Array of narrative data object

```json
[
  {
    "wsID": 39031,
    "permission": "a",
    "name": "Luna pughuahua sampling",
    "last_saved": 1559254557000,
    "users": {},
    "narrative_detail":
      {
        "creator": "maruthecat",
        "data_dependencies": "[]",
        "jupyter.markdown": "1",
        "is_temporary": "false",
        "job_info": "{\"queue_time\": 0, \"running\": 0, \"completed\": 0, \"run_time\": 0, \"error\": 0}",
        "format": "ipynb",
        "name": "Luna pughuahua sampling",
        "description": "",
        "method.MEGAHIT/run_megahit/cc91ddfe376f907aa56cfb3dd1b1b21cae8885a6": "1",
        "type": "KBaseNarrative.Narrative",
        "ws_name": "maruthecat:narrative_1547057225124"
      }
    },
```
