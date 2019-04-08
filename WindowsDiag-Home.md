# Welcome to the WindowsDiag wiki!
## GitHub site for Windows Diagnostics Tools (Data Collection and Analysis) 

![](https://www.bing.com/images/search?view=detailV2&ccid=Eqf4vo8a&id=33CF9DE1717E0CE769EAC0129D0481AA0EFF094A&thid=OIP.Eqf4vo8ae5PtwtwRpweRagHaHa&mediaurl=http%3a%2f%2fwww.pngpix.com%2fwp-content%2fuploads%2f2016%2f07%2fPNGPIX-COM-Microsoft-Logo-Icon-PNG-Transparent-500x500.png&exph=500&expw=500&q=microsoft+windows+icons&simid=608053877608877492&selectedIndex=0)
You can explore available tools/scripts from the main page, which lists all categories for Windows divisions/PODs (ADS=ActiveDirectory, DND=Devices&Deployment, NET=Networking, PRF=Performance, SHA=Server&HighAvailability, UEX=UserExperience), including an ALL folder for tools applicable for general Windows troubleshooting.

Example:   
[Tss Toolset](https://github.com/CSS-Windows/WindowsDiag/tree/master/ALL/TSS) **ALL\TSS** data collector will gather all relevant information all at once you need to troubleshoot specific issues; you just need to pick the switches for data collectors you are interested in and get them all in resulting output zipped file, e.g. collecting all in parallel: ETL debug logs, Network Trace, PerfMon-log, Procmon data, ProcDumps, LiveKd dumps, iDNA/TTD traces, Fiddler trace, PSR screenshots, screen video recording, SDP report, asf, see built in help for all options to collect simultaneously, including triggered stop of data collection right at the second the failure happens.
