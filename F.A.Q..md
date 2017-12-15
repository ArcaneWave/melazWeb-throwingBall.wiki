Frequently Asked Questions
======

How to deploy changes to server
------

### Connect to the server by SSH
To publish last changes to server you should connect it using ssh. To connect run following command in terminal:
```
ssh alexanei_public@alexanei.beget.tech
```
If you see the following message: 
```
The authenticity of host 'alexanei.beget.tech (87.236.19.244)' can't be established.
ECDSA key fingerprint is SHA256:2ue90N5S0lSxT1ceaY+E2/hvZRkaP3ozTfI0yaabZq0.
Are you sure you want to continue connecting (yes/no)?
```
, type `yes` to show, that you're trust the server. After prompting password type:
```
J{3B1O*4
```

Windows users note: to get the bash-shell follow instructions by the following link: https://habrahabr.ru/company/eset/blog/281418/

### Enter the docker environment
To enter the docker run the following command:
```
ssh localhost -p222
```

Enter the same password that was mentioned before.

### Pull changes from GitHub repository
Go to repository location: `~/alexanei.beget.tech/Meladze`
Run `git pull`.

N.B. If you made changes in static files, you should also run `python3 manage.py collectstatic` from the same directory as mentioned above.