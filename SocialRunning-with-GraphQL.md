# Dependencies
* graphene: A GraphQL framework for Python.
* flask: A web framework for Python.
* graphql-server-flask: Flask integration for the GraphQL server.
* pandas: A data manipulation library for Python.
* flask-cors: Flask extension for handling Cross-Origin Resource Sharing (CORS).
Ensure that these dependencies are installed before running the server.

```console
pip install graphene flask graphql-server-flask pandas flask-cors
```
# Data Models
## User

The User class defines the GraphQL object type for representing user information.

```python
class User(ObjectType):
    # ... (fields and resolve methods)
```
# RunningGroup
The RunningGroup class defines the GraphQL object type for representing running group information.

```python
class RunningGroup(ObjectType):
    # ... (fields and resolve methods)
```

# NewUserInput
The NewUserInput class defines the GraphQL input type for creating a new user.

```python
class NewUserInput(InputObjectType):
    # ... (fields)
```
# Mutations
## CreateUser
The CreateUser mutation allows the creation of a new user.

```python
class CreateUser(Mutation):
    # ... (arguments, fields, and mutate method)
```
# Queries
## getUserById
Retrieve user information by user ID.

```python
class Query(ObjectType):
    def resolve_getUserById(parent, info, id):
        # ... (query logic)
```

## getUserByUsername
Retrieve user information by username.

```python
class Query(ObjectType):
    def resolve_getUserByUsername(parent, info, username):
        # ... (query logic)
```

## getRunningGroupByName
Retrieve running group information by running group name.

```python
class Query(ObjectType):
    def resolve_getRunningGroupByName(parent, info, runningGroupName):
        # ... (query logic)
```

# GraphQL Schema
The GraphQL schema is defined using the Schema class.

```python
schema = Schema(query=Query, mutation=Mutation)
```

# Flask App Setup
The Flask app is set up to handle GraphQL requests and enable CORS.

```python
myWebApp = Flask("My App")
myWebApp.add_url_rule('/graphql', view_func=GraphQLView.as_view('graphql', schema=schema, graphiql=True))
CORS(myWebApp)
```

# Running the Server
The server is started using the Flask run method.

```python
if __name__ == '__main__':
    myWebApp.run(host='0.0.0.0')
```