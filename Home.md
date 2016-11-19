# Bot-plugins communication

## Plugins' endpoints

* `/handleMessage/`
	* payload: `{'user': 'some_user_id', 'message': 'user message content', context: {/* some js object */}}`
	* returns: `{'response': 'bot response in string', 'status': 'ok|fail|incapable'}`

## Bot's endpoints

* `/register/`
	* payload: `{'name': 'plugin name', 'url': 'url.to.plugin.endpoint', 'version': int}`
	* returns: `{'status': 'ok|fail|noop'}`
          * `ok` - registered a plugin correctly
          * `fail` - an error occurred
          * `noop` - bot was already registered