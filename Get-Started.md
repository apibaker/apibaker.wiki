The APIBaker is a web application generation framework from JSON. The artifacts generated is Node/Express based web application, including the REST API, API documentation and SQL to do database operation Create/Read/Update/Delete/Query. Here is an example.
```json
{
    "name": "simple_app",
    "version": "1.0.0",
    "description": "a simple sample app of api baker",
    "domain": [
        {
            "name": "main",
            "description": "main domain",
            "entity": [
                {
                    "name": "Ent",
                    "description": "ent",
                    "prop": [
                        {
                            "name": "Prop1",
                            "description": "Prop1",
                            "type": "string"
                        }
                    ],
                    "action": [
                        {
                            "name": "CreateEnt",
                            "description": "create ent",
                            "type": "Create",
                            "field": [
                                "Prop1"
                            ],
                            "path": "/ent",
                            "method": "PUT"
                        },
                        {
                            "name": "ReadEnt",
                            "description": "read ent",
                            "type": "Read",
                            "field": [
                                "Prop1"
                            ],
                            "path": "/ent/:id",
                            "method": "GET"
                        }
                    ]
                }
            ]
        }
    ]
}
```