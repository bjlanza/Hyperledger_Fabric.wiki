# Visual studio code
[https://code.visualstudio.com/docs/setup/linux](https://code.visualstudio.com/docs/setup/linux)

## Direct Download
Visit
[https://code.visualstudio.com/download](https://code.visualstudio.com/download)  
Download the current version .deb file

Go to folder where the file was downloaded and type:
 ```console
sudo dpkg -i code_VERSION_amd64.deb
```

## From repository
### Dependencies
 ```console
sudo apt update
sudo apt install software-properties-common apt-transport-https wget
```

### Import the Microsoft GPG key
 ```console
wget -q https://packages.microsoft.com/keys/microsoft.asc -O- | sudo apt-key add -
```


Enable Microsoft repository
 ```console
sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main"
```


### Install
Update the APT sources
 ```console
sudo apt update
```

 ```console
sudo apt install code
```


## Snap
 ```console
sudo snap install --classic code # or code-insiders
```



## Start Visual Studio Code

You can launch it either from the command line by typing **code** or by clicking on the VS Code icon (_Activities -> Visual Studio Code_).