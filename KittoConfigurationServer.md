# Introduction #

Kitto is a Delphi application (or service) that uses [Delphi WebBroker] (http://docwiki.embarcadero.com/RADStudio/Berlin/en/Creating_Web_Server_Applications_with_Web_Broker) to provide a web server.

---

## ExtJS 6##

Kitto already includes a copy of ExtJS 6.0 inside `Home/Resources/ext/` path.

---

Now build and start a Kitto application, for example HelloKitto, and make sure the status bar in the main form says "Started". Then Navigate to:
```
http://localhost:8080/hellokitto/home
```
For Taskitto example:
```
http://localhost:8081/taskitto/home
```
For KEmployee example:
```
http://localhost:8082/kemployee/home
```
The `-host` parameter indicates the machine where your Kitto application is running. `localhost` is fine for development. Make sure the port number is the same as specified in the Kitto application's `Config.yaml` file (the default setting is `8080`).

---

Remember that you **always** need to restart the application every time you edit `Config.yaml` in order for the changes to take effect.
