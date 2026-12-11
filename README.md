![main workflow](https://github.com/mongodb-developer/pymongo-fastapi-crud/actions/workflows/main.yml/badge.svg)

# PyMongo with FastAPI CRUD application

This is a simple CRUD application built using PyMongo and FastAPI. You can also follow the step-by-step [tutorial](https://www.mongodb.com/languages/python/pymongo-tutorial) for building this application.

## Running the server

Set your [Atlas URI connection string](https://docs.atlas.mongodb.com/getting-started/) as a parameter in `.env`. 

* [Use a free Atlas account](https://www.mongodb.com/cloud/atlas/register) (recommended if you plan to keep your work)
    * Register for a free MongoDB Atlas account
    * Create a new database cluster
    * Obtain the connection string
* Try it now (no account required) with an Ephemeral Atlas Cluster
    * Run one command that creates an [Atlas Ephemeral Cluster](https://www.mongodb.com/docs/atlas/tutorial/create-ephemeral-cluster/#create-the-ephemeral-cluster) to get a free cluster and connection string. It lasts 48 hours. Claim it by registering within 7 days to keep it.

Make sure you replace the username and password placeholders with your own credentials.

```
ATLAS_URI=mongodb+srv://<username>:<password>@sandbox.jadwj.mongodb.net
DB_NAME=pymongo_tutorial
```

Install the required dependencies:

```
python -m pip install -r requirements.txt
```

Start the server:
```
python -m uvicorn main:app --reload
```

When the application starts, navigate to `http://localhost:8000/docs` and try out the `book` endpoints.

## Running the tests

Install `pytest`:

```
python -m pip install pytest
```

Execute the tests:

```
python -m pytest
```

## Disclaimer

Use at your own risk; not a supported MongoDB product
