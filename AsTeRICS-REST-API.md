To allow remote communication with the AsTeRICS Runtime Environment (ARE), the ARE REST API was developed. It allows manipulation of resources through a set of HTTP methods such as GET, POST, PUT and DELETE.
Apart from the regular REST functions, an event mechanism through [Server Sent Events (SSE)](https://www.w3schools.com/html/html5_serversentevents.asp) is provided. With this mechanism, ARE can broadcast messages to anyone who subscribes and inform when an event occurs.
The API uses HTTP status codes to declare an error in a call. Specifically, when an error occurs, the response will contain a 500 HTTP status code (Internal Server Error) with an ARE-produced error message inside the HTTP response body.

The base URI for REST operations is:

```http://<hostname>:8081/rest/<restmethod>```

_The default port number is 8081, but can be overridden in the file ```ARE/areProperties```_

In order to get a list of all available REST methods use the REST method ```http://localhost:8081/rest/restfunctions```

# References
* [Complete REST API documentation](https://github.com/asterics/AsTeRICS/blob/master/Documentation/REST_API.pdf)
* [REST API demo page](http://asterics.github.io/AsTeRICS/webapps/startpage/index.html#submenuRest)

# Prerequisites
* [AsTeRICS 3.0 installed and ARE running](https://github.com/asterics/AsTeRICS/releases/tag/v3.0)
* [areCommunicator.js, JSMap.js and  jquery-3.2.1.min.js libraries](https://github.com/asterics/AsTeRICS/tree/v3.0/ARE_RestAPIlibraries/clientExample/javascript)


# Example 1 - Model start/stop
In this example you will learn how to stop and start the currently deployed ARE model.

1. Start the ARE (ARE.exe|start.bat|start.sh)
2. Copy and paste the following HTML/Javascript snippet into a text editor, save it as ```restapi-start_stop-model.html``` somewhere on your hard drive.
3. Open the file in a browser.

```html
<html>
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">

    <!-- Include areCommunicator.js library and it's dependencies, you could also include jquery directly from their page. -->
    <script src="https://cdn.rawgit.com/asterics/AsTeRICS/v3.0/ARE_RestAPIlibraries/clientExample/javascript/areCommunicator.js"></script>
    <script type="text/javascript" src="https://cdn.rawgit.com/asterics/AsTeRICS/v3.0/ARE_RestAPIlibraries/clientExample/javascript/jquery-3.2.1.min.js"></script>
    <script src="https://cdn.rawgit.com/asterics/AsTeRICS/v3.0/ARE_RestAPIlibraries/clientExample/javascript/JSmap.js"></script> 
     
    <title>REST client - Model stop/start</title>
    <script type="text/javascript">
      /* This is an example of how to use the ARE Javascipt framework for the communication
        with the ARE Restful Services.
        
        The location of the server should be defined with the 'setBaseURI(<url>)' method.
        
        A success-callback function and an error-callback function should be passed as an argument
        for every function.
      */
      setBaseURI("http://localhost:8081/rest/");
      
      function START_MODEL() {
        startModel(defaultSuccessCallback, defaultErrorCallback);
      }
      
      //stopModel
      function STOP_MODEL() { 
        stopModel(defaultSuccessCallback, defaultErrorCallback); 
      }
      //Callback functions to be called in case of success or error.
      function defaultSuccessCallback(data, HTTPstatus) { alert("Success message: "+data); }
      function defaultErrorCallback(HTTPstatus, AREerrorMessage) { alert("Error message: "+AREerrorMessage); }
    </script>
  </head>
  <body>
    <div id="content">
      <h1>REST client - Model stop/start</h1>
      <button onclick="START_MODEL()" title="Description: Changes the state of the deployed model to STARTED &#013;Ouput: alert"> Start model </button>
      <br/>      
      <button onclick="STOP_MODEL()" title="Description: Changes the state of the deployed model to STOPPED &#013;Ouput: alert"> Stop model </button>
      <br/>
    </div>
  </body>
</html>
```


# Example 2 - Model upload
This examples shows how a model (XML string) can be uploaded to the ARE.

1. Start the ARE (ARE.exe|start.bat|start.sh)
2. Copy and paste the following HTML/Javascript snippet into a text editor, save it as ```restapi-upload-model.html``` somewhere on your hard drive.

```html
<html>
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">

    <!-- Include areCommunicator.js library and it's dependencies, you could also include jquery directly from their page. -->
    <script src="https://cdn.rawgit.com/asterics/AsTeRICS/v3.0/ARE_RestAPIlibraries/clientExample/javascript/areCommunicator.js"></script>
    <script type="text/javascript" src="https://cdn.rawgit.com/asterics/AsTeRICS/v3.0/ARE_RestAPIlibraries/clientExample/javascript/jquery-3.2.1.min.js"></script>
    <script src="https://cdn.rawgit.com/asterics/AsTeRICS/v3.0/ARE_RestAPIlibraries/clientExample/javascript/JSmap.js"></script> 
     
    <title>REST client - Model upload</title>
    <script type="text/javascript">
      /* This is an example of how to use the ARE Javascipt framework for the communication
        with the ARE Restful Services.
        
        The location of the server should be defined with the 'setBaseURI(<url>)' method.
        
        A success-callback function and an error-callback function should be passed as an argument
        for every function.
      */
      setBaseURI("http://localhost:8081/rest/");
      
      //uploadModel
      function UPLOAD_MODEL() {
        var modelInXML = document.getElementById("UMmodel").value;
        uploadModel(defaultSuccessCallback, defaultErrorCallback, modelInXML);
      }
      
      //Callback functions to be called in case of success or error.
      function defaultSuccessCallback(data, HTTPstatus) { alert("Success message: "+data); }
      function defaultErrorCallback(HTTPstatus, AREerrorMessage) { alert("Error message: "+AREerrorMessage); }
    </script>
  </head>
  <body>
    <div id="content">
      <h1>REST client - Model upload</h1>
      
      <button onclick="UPLOAD_MODEL()" title="Description: Deploys the model given as a parameter &#013;Ouput: alert"> Upload model </button>
      <input placeholder="modelInXML" type="text" id="UMmodel"/>
      <br/>
    </div>
  </body>
</html>
```

3. Open the file in a browser.
4. Open the following [model file](https://raw.githubusercontent.com/asterics/AsTeRICS/v3.0/bin/ARE/models/ImageDemo.acs) with a text editor and copy and paste the model xml string into the given field.
5. Click onto ```Upload Model```


# Example 3 - Change plugin properties

# Example 4 - Send data to input port

# Example 5 - Trigger plugin event