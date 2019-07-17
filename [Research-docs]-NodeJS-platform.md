# 1. What is NodeJS?
* NodeJS is a runtime environment for executing JS code 
* It runs on the V8 engine as JavaScript does but uses asynchronous programming.

> Why NodeJS is asynchronous?


_The answer is : Event Loop!_ 

When a request has been sent to the OS (file opening, downloading a file etc.), it returns as an event to libUV. The event loop in libUV keeps checking the queue inside the libUV if something has happened. Whatever happens, it gets placed in the queue as an event. When an event finishes, libUV processes it and sends it to V8 as a callback.
Since the whole process of events coming from the OS, event loop in libUV checking the queue if an event is happening or done processing, V8 running the code synchronously and receiving the callback from libUV when an event is done processing happens inside NodeJS at the same time, it makes NodeJS asynchronous in nature

![](https://3.bp.blogspot.com/-AiBFxd1KHlY/WaxtwTR55iI/AAAAAAAAniQ/AdtGn4NF8g8k2WODolZk2MEr7HAHuEj6QCLcBGAs/s1600/blog%2Bnodejs.png)


_example 1_

![](https://i.imgur.com/NJQEMzP.png)
_example 2_

![](https://i.imgur.com/TS321p7.png)
# 2. Install
* Download at  https://nodejs.org/en/download/ 
* Or download and install using nvm library (useful for management multiple version in one device) 

 `nvm install <version>`
* Change other version : 
` nvm use <other version>
`

* Check version of node and npm :
`node --version` or `node -v`
`npm -v`
* Create  manifest file(contains the metadata of the project)

`npm init` or `npm init --yes`
* e file .js : 
    * `node filename `
    * `npm start `
![](https://i.imgur.com/PBkdENU.png)

View feature and using of module at : [https://nodejs.org/dist/latest-v12.x/docs/api/](https://nodejs.org/dist/latest-v12.x/docs/api/) 

