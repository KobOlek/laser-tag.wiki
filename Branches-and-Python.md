# Branches
When you're done with software and hardware, and ready to try the project out, clone the repo with any method you like.

If you don't understand what are those branches:

- ```main``` - the most stable code that should be working perfectly;

- ```exp``` - nightly build. Expect it to have new features, but worse performance/stability than ```main```;

- ```server-test``` - ```exp``` fork that has a web-server implementation using flask.

# Configuring Python
When you found your perfect match, it's time to set everything up. Create a venv in laser-tag-alpha folder with picamera2 included using:
```bash
python3 -m venv --system-site-packages env
```
where ```env``` is your folder name. If you want to keep everything clean, add a dot on the start, like this: ```.venv```

Now the most common step - get into the venv using ```.venv/bin/activate```, and install everything needed. Keep in mind that different branches may have different requirements.
```bash
pip install -r requirements.txt
```


