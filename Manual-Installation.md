### How to get started:

* Ensure that you can run scripts you have downloaded, by calling `Set-ExecutionPolicy`. I recommend the `RemoteSigned` policy. See [Using the Set-ExecutionPolicy Cmdlet](http://technet.microsoft.com/en-us/library/ee176961.aspx) and [Running Windows PowerShell Scripts](http://technet.microsoft.com/en-us/library/ee176949.aspx) for more information.
* Download the ZIP for the [latest release](https://github.com/pkjaer/tridion-powershell-modules/releases).
* Open the _Properties_ of the ZIP file and click the _Unblock_ button (if available).
* Extract all files from the ZIP and place them in a new _Tridion-CoreService_ directory in your PowerShell Modules folder (default: %UserProfile%\Documents\WindowsPowerShell\Modules).
  * Create the necessary directories if they do not exist already.
* Start a new PowerShell terminal and type: `Import-Module Tridion-CoreService`
* Optionally, set the Tridion version and connection options by calling `Set-TridionCoreServiceSettings`. By default it will connect to a 2011 SP1 Core Service on the local machine using wsHttp. That works on all supported Tridion versions, but if you have a newer version installed you may wish to update the version used by the modules.
* Call `Get-TridionUser` to test if everything is working. 


### Help

You can get the list of all of the commands by typing this in PowerShell: 
`Get-Command -Module Tridion-CoreService` 

Each of the commands also has help information available (including examples), which you can read by calling `Get-Help nameOfCommand` (e.g. `Get-Help Get-TridionUser`).


If you have any issues or questions, feel free to add an entry under [Issues](/pkjaer/tridion-powershell-modules/issues).