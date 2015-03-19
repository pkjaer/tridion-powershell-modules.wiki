
This project contains a **Windows PowerShell module** that allow you to easily interact with the **SDL Tridion** content management system and perform various administrative tasks.

Currently supported Tridion versions: 2011 SP1, 2013 GA, and 2013 SP1.


### How to get started:

* Ensure that you can run scripts you have downloaded, by calling Set-ExecutionPolicy. I recommend the RemoteSigned policy. See [Using the Set-ExecutionPolicy Cmdlet](http://technet.microsoft.com/en-us/library/ee176961.aspx) and [Running Windows PowerShell Scripts](http://technet.microsoft.com/en-us/library/ee176949.aspx) for more information.
* Download the latest files [from here](https://drive.google.com/file/d/0B-59cCi_8LTZNlN2U1EwckpaZU0/edit?usp=sharing).
* Open the _Properties _of the ZIP file and click the _Unblock_ button (if available).
* Extract all files from the ZIP and place them in a new _Tridion-CoreService_ directory in your PowerShell Modules folder (%UserProfile%\Documents\WindowsPowerShell\Modules).   
  * Create the necessary directories if they do not exist already.
* Start a new PowerShell terminal and type: _Import-Module Tridion-CoreService_
* Optionally, set the Tridion version and connection options by calling _Set-TridionCoreServiceSettings_. By default it will connect to a 2011 SP1 Core Service on the local machine using wsHttp.
* Call _Get-TridionUser_ to test if everything is working. 


### Help

You can get the list of all of the commands by typing this in PowerShell: _Get-Command -Module Tridion-CoreService_. 

Each of the commands also has help information available (including examples), which you can read by calling _Get-Help command_ (e.g. _Get-Help Get-TridionUser_).


If you have any issues or questions, feel free to add an entry under [Issues](/pkjaer/tridion-powershell-modules/issues).