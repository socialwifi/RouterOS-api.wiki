## Connection
`#! /usr/bin/python`

`import routeros_api`
`import collections`

`connection = routeros_api.RouterOsApiPool('IP', username='admin', password='')`
`api = connection.get_api()`

## Get Lists Queues

`list_queues = api.get_resource('/queue/simple', structure=collections.defaultdict(routeros_api.api_structure.StringField, disabled=routeros_api.api_structure.BooleanField())) `

`print (list_queues.get())`

`raw_input()`
