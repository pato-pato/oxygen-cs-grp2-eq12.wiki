
## Docker image and pushing to DockerHub

As part of our pipeline, we compile our project and if the build is successful, we create a new docker image with 2 tags and push the image to DockerHub

## The pipeline

![image](https://github.com/pato-pato/oxygen-cs-grp2-eq12/assets/83374756/f55956e9-2174-49b4-8e01-2c5de67091bb)

### The build

The pipeline starts by building the application. If the build fails, it won't execute the next steps. By building the Python application, we also execute tests and if any test fails, the build will fail.

```
  build:

    runs-on: ubuntu-latest
    env:
      TOKEN: ${{ secrets.TOKEN }}
      HOST: ${{ secrets.HOST }}
      TICKETS: TICKETS
      T_MAX: T_MAX
      T_MIN: T_MIN
      DATABASE_HOST: DATABASE_HOST
      
    steps:
    - uses: actions/checkout@v3
    - name: Set up Python 3.8
      uses: actions/setup-python@v3
      with:
        python-version: "3.8"
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install flake8 pytest
        if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
    - name: Lint with flake8
      run: |
        # stop the build if there are Python syntax errors or undefined names
        flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
        # exit-zero treats all errors as warnings. The GitHub editor is 127 chars wide
        flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics
    - name: Test with pytest
      run: |
        pytest
```


### The docker image
After the build is successful, we checkout our code and create a docker image and push it to DockerHub in one go. The docker image that is pushed is identified with the tag 'latest' to differentiate it with older versions and is also given another unique tag based on the job number given by GitHub.

```
    publish-docker:
    runs-on: ubuntu-latest
    needs: build
    
    steps:
    - name: Check out code
      uses: actions/checkout@v3
      
    - name: Log in to Docker Hub
      uses: docker/login-action@v2
      with:
        username: ${{ secrets.DOCKER_HUB_USERNAME }}
        password: ${{ secrets.DOCKER_HUB_ACCESS_PASSWORD }}
        
    - name: Build and push Docker image
      uses: docker/build-push-action@v4
      with:
        context: .
        push: true
        tags: log680eq12/hvac:latest , log680eq12/hvac:${{github.run_number}}
```