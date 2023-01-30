Need:

  * The latest project WAR file, located [here](https://code.google.com/p/automated-texting-service/downloads/list).
  * A Web-server that hosts WAR files.  I use the Binary version of the Apache Tomcat v6.0 Server, located [here](http://tomcat.apache.org/download-60.cgi).  Make sure you download the right Binary version according to your OS.
  * A Web-based Texting Host like [http://www.textmarks.com](http://www.textmarks.com) (TextMarks calls the Web-server and the Web-server returns what needs to be in the text.)
  * A knowledge of router port forwarding.

**Server Setup**

Steps:
  1. Download the WAR Web-server.
  1. If archived, unarchive the WAR Web-servers software.
  1. Find out what port(s) the WAR Web-server is going to be using.  (Apache Tomcat v6.0 is using 8080.)
  1. Open the Web-servers port(s)
  1. Download the latest project WAR file.
  1. Move the WAR file into your Web-servers specified spot.  (For Apache Tomcat v6.0 it is is the "webapps" folder.)
  1. Start your Web-server.  (For Apache Tomcat v6.0 you start it by    double-clicking the file named "startup", if you want to shut it down double-click the file "shutdown", both are in the "bin" folder.)
  1. Test to see if your Web-server works by replacing IPHERE in the following link, with your external IP (If you don't know it you can get it here: [http://www.whatismyip.com](http://www.whatismyip.com)) and replacing PORTHERE with your Web-server port number then pasting it in your web-broswer: http://IPHERE:PORTHERE/TextingService/
  1. f the link went through then you should've seen "Texting Service Page" printed to your web-browser screen and you can go onto the next set of steps called "SMS Host Setup".  If not then visit my Wiki page called "Troubleshooting" before continuing.

**SMS Host Setup**

You send your texts to your SMS host and then the SMS Host redirects them to your web-server.  This is where it gets tricky.

Steps:
  1. Sign-up for your SMS Host, but you might want to read this first to make sure your SMS Host does what's required.  (TextMarks does)
  1. You might have to setup a group before you can use the service, if this is so create your group.  (In TextMarks you do because there is more than one account so it needs to know to do with YOUR message, not others and the only way for it to know is if you text a group name while you're texting the actual message)
  1. Find where you can configure how the Texts are sent to the web-server.  (In TextMarks it's in your groups settings under API)
  1. Now scan your options and make sure you can send the Text via a URL based protocol (like entering a link).  (You can using TextMarks it's located under "Callback URL")
  1. Now search the page for how to add a message and phone number variable to the URL.  (In TextMarks you type \p where the phone number needs to go in the URL and \0 where the message needs to go.)
  1. Okay keep this in your mind IPHERE needs to be replaced with your external IP which we used in setting-up your Web-server, PORTHERE needs to be replaced with the port your Web-server uses, PHONEHERE needs to be replaced with the phone number variable (\p for TextMarks) that your SMS Host uses, and MESSAGEHERE needs to be replaced with the message variable (\0 for TextMarks) that your SMS Host uses.
  1. Now using all of that information change this Web URL and paste it where it asks you in your SMS Host, this is the URL that is being called by your SMS Host every time someone texts it, this allows the message and phone number to be transferred to the web-server so it can run all of the calculations and send back to the SMS Host what needs to be in the text message (For TextMarks you paste it in the Callback URL spot).  This is the Web URL: http://IPHERE:PORTHERE/TextingService/TextingServicePreset?phone=PHONEHERE&msg=MESSAGEHERE
  1. You're almost done now!  Make sure that this Web-server redirect is enabled.  (For TextMarks you need to check "Enable API Integration on text requests?" under the setting page)
  1. Lastly get the texting/phone number of your SMS Host and try   texting it, and see what happens.  Remember that if you have a group you will need to specify that group in the text.  (For TextMarks you text: "groupnamehere messagehere" to 41411 from your phone) If your Texting Service worked then you should receive a text in the next 8-15 seconds.  Unless you put in a command the server should have responded with your phone number and message.
  1. If your Texting Service didn't respond and you didn't receive a message or if you did receive a message but it was an error code and not what you expected then refer to the "Troubleshooting" page on the wiki.
