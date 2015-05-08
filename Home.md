Welcome to the smartcardpp wiki!

### Logging / Debuging in esteid drivers
    To turn on logging set SMARTCARDPP_DEBUG enviroment variable and set it`s 
    value to 1.
    Log file will be written to users temp folder.
### Turn off PINPAD detection
   Set SMARTCARDPP_NOPINPAD = 1 enviroment variable
### Turn on extended APDU
  Set SMARTCARDPP_EXTAPDU = 1 enviroment variable
Error 0x0000045d is returned when used with reader without extended APDU support.