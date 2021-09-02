# Graphic process monitoring

Opmon has the capability to broadcast the metrics and the ERS logs (all severity levels) to a database. 
From here, a graphic user interface based on [Grafana](https://grafana.com/) can be used to monitor the status of the system. 

In general, the receiving database and the Grafana server can be setup anywhere using a pocket. 
But running from CERN it's possible use the system installed there. 
What is left to the user is simply to pass the information of the configuration python script on where to broadcast the data. 
This is simply done using the flags `--opmon-impl` and `--ers-impl` for the minidaqapp configuration scripts. 
Both flags requires one possible choice between `cern` and `pocket`. 
Left to the default values, stdout and a json file are used respectively for ERS logs and metrics. 
In case the pocket version is desired, it's possible to set the url to be used using the option `--pocket-url`. 

These instructions focus on the CERN variant of the implementation, that can be used from any server in the CERN domain, not only `np04` machines. 

## Access to the CERN Grafana server

These instructions should be used if your application is configured using 
```bash
--opmon-impl cern --ers-impl cern
```

From your own machine, outside the CERN domain, the first thing to do is to open a ssh tunnel. This can be achieved simply by
```bash
ssh -N -D 8080 <your_cern_username>@lxtunnel.cern.ch
``` 
You will be required your password, then the command will hang there. It is correct. 

The next thing to do is to configure your browser with a SOCKS proxy. 
I found that Firefox has the best support for this feature as you simply need to install the plugin foxyproxy and the system will run easily. 
Whatever solution you use to add the proxy, the settings will be
 - host: localhost
 - port: 8080
 - no usernames or password should be required

The last thing to do is to connect to the CERN grafana server at the address [http://np04-srv-009:3000](http://np04-srv-009:3000)

Just log in and start using the dashboards. 
If you don't have your credentials, which are specific for this server, follow the [procedure](https://github.com/DUNE-DAQ/minidaqapp/wiki/Graphic-process-monitoring#how-to-get-the-credentials-for-the-cern-grafana) and create your account.

## Grafana dashboards

Once you log in you should see something like
![Grafana homepage](https://user-images.githubusercontent.com/31312964/131866198-128901c3-5c9b-4f9c-a675-f12c62dd91fb.png)
From here you select your desired dashboard(s) and start monitoring your process. 
The dashboard can be open either before or after you started the process: it does not matter because the intermediate database is always online. 

The whole thing is rather intuitive yet documentation is available [here](https://grafana.com/docs/grafana/latest/dashboards/?pg=docs).

## Useful options for configuration



## How to get the credentials for the CERN grafana

If you never logged in your page should look more or less like this ![Grafana login](https://user-images.githubusercontent.com/31312964/131863191-f219e9f3-a1d4-426c-98a9-28c6b0e8ddf6.png)

The username and password for this server has to be given to you. 
Pop a message to `#np04-daq-integration` slack channel and someone will email you the email to set the credential. 
You will receive an email with a link to create your account. 
It is possible that the link you will receive will start with `localhost:` in that case the link might not work. 
Just copy it in your browser with the SOCKS proxy, and replace localhost with `np04-srv-009`, it should work.
