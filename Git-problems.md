The hosting site for this project is quite unstable, so problems may occur when executing git commands. In this page we indicate the actions to execute in case of error.

* The git server has an invalid ssl key:
Execute `git config --global http.sslVerify false` to ignore the keys.

* I can't clone from the server:
Use the IP address instead the domain name. FEx: `git clone https://10.128.60.232/moonlight/cppmicroservices.git`