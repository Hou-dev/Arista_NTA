# Arista_NTA
Getting Started with Arista NTA
If you are on Windows you will need to install WSL and Linux you will need a few packages.
To install WSL on Windows you will need to run.

```
wsl --install Ubuntu
```


1. Install pip and python virutal environment.

```
sudo apt install python3-pip python3-venv
```

2. Create a virtual environment so system python libaries are kept seperate.

```
python3 -m venv /home/username/arista_nta
```

3. Set the source to the folder you just created.

```
source /home/username/arista_nta/bin/activate
```

4. Install Ansible

```
pip3 install --user ansible 
```

5. Install AristaNTA

```
pip3 install anta
```

## Results should be similar to below once ran.

![Results](https://www.packetswitch.co.uk/content/images/size/w1000/2024/06/image-29.png)