# Outline
This document shows us how to generate a "(Pre)-Master-Secret log" file. 

1. Add an environment variable name "SSLKEYLOGFILE" value "$<Full_Patch_File_Name>" e.g c:\tls\aa.tls
2. Begin capture network trace via Wireshark.
3. Open the URL with chrome.
4. Stop capture.
5. Open menu "Edit" - "Preference" 
6. Drop down the list of "Protocols", find the SSL. 
7. Select the SSL key Log file in "(Pre)-Master-Secret log file".

After that you could see the TLS Application data become HTTP frame. 