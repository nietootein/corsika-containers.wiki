# Welcome to the corsika-containers wiki!

## Incomplete Docker cheatsheet

* Build image from dockerfile:

`$ docker build -t your_tag:your_version -< dockerfile`

* Run image interactively:

`$ docker run -it --name handle_name your_tag:your_version`

* Tar image for sharing without registry:

`$ docker save my_image > my_image.tar` 