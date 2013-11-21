1. **Can I reload my imported data with a different model?**   
Yes, by saving the session and importing the session file as a data file.
However, background correction and parameters are lost.

2. **Plot Export: In Windows, the "tau" is exported as a little square. Do I have the wrong font settings?**  
The "tau" = square error is a unicode probelm in Windows. You need to install MiKTeX (http://miktex.org/) and go to "Preferences->Use Latex". It is important to install MiKTeX with automatic package download (there is a small checkbox somewhere during install). Creating the first plot then takes a while because some packages are downloaded in the background. Then everything should work fine.