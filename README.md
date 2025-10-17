# Simple Django App
This is a simple, minimal Django app intended to help understand the main aspects of working with Django.

## Usage Instructions
Clone this repository e.g.

```
git clone git@github.com:deparkes/simple-django-app.git
```

Navigate to the 'cool_counters' Django project:

```
cd simple-django-app/cool_counters
```

Run docker build command to build the image
```
docker build -t <Image name> .
```

Run docker run command to start the container
```
docker run -d --name <container name> -p 8000:8000 <image name>
```

Navigate to to http://127.0.0.1:8000
