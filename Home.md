## Flask Application Using github API!
#### 3 Apis

`1)/<username>` - basic details like name, profile pic and list of all repos  
`2)/<username>/<repo-name>` - list tree structure of repo  
`3)/tree/<file-type>/<file-path>?url=<url>` - either get folder or file. in case of folder it list out corresponding folder, and in case of file it displays text content or image   

### Deployed on Heroku
`base url` - [https://githuba.herokuapp.com](https://githuba.herokuapp.com)  
`Examples : `  
[https://githuba.herokuapp.com/shedolkar12](https://githuba.herokuapp.com/shedolkar12)  
[https://githuba.herokuapp.com/shedolkar12/rr](https://githuba.herokuapp.com/shedolkar12/rr)   
[https://githuba.herokuapp.com/tree/tree/img?url=url](https://githuba.herokuapp.com/tree/tree/img?url=https://api.github.com/repos/shedolkar12/rr/git/trees/3c195850ec51cec6c8267dfafe446607f7b14480)   
[https://githuba.herokuapp.com/tree/blob/manage.py?url=url](https://githuba.herokuapp.com/tree/blob/manage.py?url=https://api.github.com/repos/shedolkar12/rr/git/blobs/ff0bce48c872cff8c805ce8207147222e68d0331)