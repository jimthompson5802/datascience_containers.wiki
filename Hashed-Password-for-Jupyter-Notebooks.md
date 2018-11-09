# Create Hashed Password for Jupyter Notebooks

#                     **------DEPRECATED------**

One method to set up the hash password is to run the following:
```
python -c"from notebook.auth import passwd;print(passwd('the_password_I_want'))"
```

This will print a string in the form of `sha1:123456789abc......`, where `.....` are the rest of the hashed password.  

In the file `set_env_variables` for the container with the Jupyter notebook, add this line:

 `export NOTEBOOK_PASSWORD=sha1:123456789abc......` 