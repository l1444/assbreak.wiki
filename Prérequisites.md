You need to install [chromedriver](https://chromedriver.chromium.org) and when you have it installed, you must put it in the environment variables.

How to put chromedriver in the path :

```
Control Panel > System and Security > System > Advanced System Settings > Environment Variable > System Variable > New > Path > /path/chromedriver.exe
```

And to check if it is well installed, run the command prompt (cmd) and write : 

```
chromedriver
```

And it returns this to you :

```
Starting ChromeDriver 87.0.4280.20 (c99e81631faa0b2a448e658c0dbd8311fb04ddbd-refs/branch-heads/4280@{#355}) on port 9515

Only local connections are allowed.
Please see https://chromedriver.chromium.org/security-considerations for suggestions on keeping ChromeDriver safe.
ChromeDriver was started successfully.
```
Instead of having 87.0.4280.20, you must have the current version of chromedriver.

Then you need to install [Selenium Grid](https://www.selenium.dev/downloads/) version 3.141.59 and rename it to selenium.jar, and before you need to have Java but I think you have it ;)

I advise you to put all your files on the chromedriver configuration on the C:/webdrivers folder you created.

And in this folder, you could put selenium.jar and chromedriver.exe

Then you have to get on the file thanks to :

```batch
cd C:/webdrivers
```

And you will have to write in the console :

```
java -jar selenium.jar
```

And if all goes well, normally you will get this message :
```
15:21:14.131 INFO [GridLauncherV3.parse] - Selenium server version: 3.141.59, revision: e82be7d358

15:21:14.284 INFO [GridLauncherV3.lambda$buildLaunchers$3] - Launching a standalone Selenium Server on port 4444

2020-11-23 15:21:14.383:INFO::main: Logging initialized @785ms to org.seleniumhq.jetty9.util.log.StdErrLog

15:21:14.989 INFO [WebDriverServlet.<init>] - Initialising WebDriverServlet

15:21:15.781 INFO [SeleniumServer.boot] - Selenium Server is up and running on port 4444
```

Now you have to leave only selenium open;) and each time you have to run the program, you have to run selenium.