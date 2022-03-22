When you run 'npm test', the `karma.conf.cjs` file is consulted for the test runner. 

This file has a port, and a setting that kills the test runner once all tests are run: 

```

    // web server port
    port: 9876,
    ...
    // Continuous Integration mode
    // if true, Karma captures browsers, runs the tests and exits
    singleRun: true,     // <-- Change this to false
```

You will want to change the `singleRun: true` setting to `false`, then fire off an `npm run test`. Pay attention to which port the test runner binds to- if there are previous test runners still running on your system, it'll keep adding one to the port number. 

Startup terminal logs should look like this: 

```
21 03 2022 10:59:52.518:WARN [karma]: No captured browser, open http://localhost:9876/ // <-- note port number
21 03 2022 10:59:52.556:INFO [karma-server]: Karma v6.3.17 server started at http://localhost:9876/
21 03 2022 10:59:52.557:INFO [launcher]: Launching browsers ChromeHeadless with concurrency unlimited
21 03 2022 10:59:52.560:INFO [launcher]: Starting browser ChromeHeadless
21 03 2022 10:59:53.179:INFO [Chrome Headless 99.0.4844.74 (Mac OS 10.15.7)]: Connected on socket LKmWt-oi6cHoXFp-AAAB with id 94531101
```

now connect to localhost:9876 (or whatever port the test runner picked) to bring up the karma test runner page: 

You should see something like: 
![image](https://user-images.githubusercontent.com/1887955/159295062-2886b840-5bbf-4de7-96b0-27fc8cb48cac.png)


Clicking the 'debug' button will take you to a new page where you can debug and step through the tests. 