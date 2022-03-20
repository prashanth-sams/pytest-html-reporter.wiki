#### How to enable Travis on every pull request?

<img width="1084" alt="Pasted_Image_20_03_2022__4_55_PM" src="https://user-images.githubusercontent.com/2948696/159163734-45231d15-371f-405f-b0bd-edd1f67a08d7.png">

> remove the below snippet from `.travis.yml`
```
env:
  jobs:
    - TRAVIS_PULL_REQUEST=false
```