<h1>Welcome to the TorrentBox wiki!</h1>



  * [What is TorrentBox?](#what-is-torrentbox--)
  * [What is the scope of this project?](#what-is-the-scope-of-this-porject--)
  * [Prerequisites](#prerequisites-)
  * [Install NodeJS](#install-node-js-)
  * [Install MongoDB](#install-mongodb-)
  * [Setup](#setup-)
  * [Run App](#run-app-)



## What is TorrentBox ? <a id="chapter-1"></a>
TorrentBox is a NodeJS webapp .


## What is the scope of this porject ? <a id="chapter-2"></a>
This project born from personal needing. Only for me. I'm sorry.


## Prerequisites <a id="chapter-3"></a>
   * NodeJS (supported 5.1.0v and greater) [Download](https://nodejs.org/dist) [Install](#install-node-js-)
   * MongodDB (supported 3.0 and greater) [Install](https://docs.mongodb.org/manual/installation/)


## Setup <a id="chapter-4"></a>
   ```text
      > $ mongo
      >   use torrent
      >   db.users.save( {username:"yourname"} )
      >   db.createCollection("downloading",{capped:false,autoIndexId:true})
      >   db.createCollection("folder",{capped:false,autoIndexId:true})
```


## Run App <a id="chapter-5"></a>
```text
     > $ node --harmony release.js
```
 After open another window of terminal and prompt (this is optional only for check MongoDB on Mongo-Express)
```text
      > $ cd node_modules/mongo-express/ && node app.js -u user-mongodb -p password-mongodb -d torrent
```

## Install Node JS <a id="chapter-6"></a>
* From Source Code
```text
      > $ ./configure
      > $ make
      > $ make install
```
* For Raspberry Pi B
```text
      > $ wget http://nodejs.org/dist/v0.10.5/node-v0.10.5-linux-arm-pi.tar.gz
      > $ cd /usr/local
      > $ sudo tar xzvf ~/node-v0.10.5-linux-arm-pi.tar.gz --strip=1
```



## Install MongoDB <a id="chapter-7"></a>
* Raspberry Pi B+   with Jessie 
[Instructions](https://github.com/svvitale/mongo4pi)
* Other OS and boards 
[Official Installation] (https://docs.mongodb.org/v3.0/installation/)
