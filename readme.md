## Introduction
create this project about predict diabetes type and existance 
## Tools and Technology
- xgboost==3.0.5
- scikit-learn==1.7.1
- tensorflow==2.20.0
- pydantic==2.11.7
- pandas==2.3.2
- lightgbm==4.6.0
- keras==3.11.3
- joblib==1.5.2
- fastapi==0.116.1
- mlflow==3.3.2
- seaborn==0.13.2
- matplotlib==3.10.6
- gunicorn
- uvicorn
- docker 
## Run project
1) entry to the place where main.py exist 
```shell
    cd advertising/machine_learning
```
2) launch app using docker
```shell
docker build -t advertisings .

docker run -p 8000:8000 advertisings 

```
## Test project
1) postman
````json
{
    "TV": 10,
    "Radio": "30.5",
    "Newspaper": 20.0
}

````
