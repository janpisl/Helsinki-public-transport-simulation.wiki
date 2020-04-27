The interface between the web frontend and the simulation backend is implemented using Flask, a python web framework.

Basic Flask usage documentation: https://flask.palletsprojects.com/en/1.1.x/quickstart/#a-minimal-application

In short, to start the Flask web server, run these in the repo root:

```
export FLASK_APP=transit_simulation/api.py
flask run
```

Setting FLASK_APP environment variable may have different syntax on windows. See the docs linked above.

Every time you update the code, start `flask run` again.

When flask is running, go to `http://127.0.0.1:5000/`. You should see a message that the api is running.

# Implemented endpoints

- `http://127.0.0.1:5000/` - root endpoint. returns a status message.
- `http://127.0.0.1:5000/predict_arrival/323/123` - run the simulation. This is just a demo for now. The url form is: '/predict_arrival/<route_id>/<station_id>'. Currently both ids are ignored (may be any value)