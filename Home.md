Welcome to the XER-JavaScript-Plugin wiki!
# Introduction
The Xidio Event Reporter (XER) JS plugin is served as a client-end analytic tool to report all user activities to FAS (Fabric Analytic Service), the reported event data are consumed by the Analytics platform to plot out user browsing trends on watchable APPs. Please contact Jason Jiang, Andy Hu, Tao Feng or Leon Wang if you have questions regarding XER Js plugin.   
# How to use WER JS plug in
To use WER JS plug in, a user needs include three js files into his app. They are user-­‐event-­‐reporter.js, main_analytic_jquery.js and user-­‐event-­‐reporter-­‐jquery.js. For web application, you can add these three files as below:

`<script type="text/javascript" src="http://analytics-js-plugins.s3-website-us-east-1.amazonaws.com/analytics/userevent-reporter.js"></script>`

`<script type="text/javascript" src="http://analytics-js-plugins.s3-website-us-east-`
`1.amazonaws.com/analytics/main_analytic_jquery.js"></script>`

`<script type="text/javascript" src="http://analytics-js-plugins.s3-website-us-east-1.amazonaws.com/analytics/userevent-reporter-jquery.js"></script>`

A user also needs download configuration.js via the link below and save it in JavaScript directory:

http://analytics-js-plugins.s3-website-us-east-1.amazonaws.com/analytics/configuration.js

The configuration.js defines a js global variable as Json format, the Json variable contains four keys, and user can modify the value of each key with constant value or JS call back functions.

For example:

`Appconfig ={`
`appName : 'Web App',`
`userId : function(){return '10187'},`
`zipCode : function(){ return 94089},`
`reportEvent : true`
`}`
