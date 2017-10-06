## Getting a list of items ##
This function returns a list of items within a given organizational item, optionally recursively and filtered by item types.

### The Code
	function Get-TridionChildItem([string]$Id, [int[]]$ItemTypes, [switch]$Recursive, [switch]$ExpandProperties)
	{
		$client = Get-TridionCoreServiceClient;
		$filter = new-object Tridion.ContentManager.CoreService.Client.OrganizationalItemItemsFilterData;
		$filter.ItemTypes = $itemTypes;
		$filter.Recursive = $true;

		if ($ExpandProperties)
		{
			return $client.GetList($id, $filter) | Get-TridionItem;
		}
		else 
		{
			return $client.GetList($id, $filter);	
		}
		$client.Close();
	}

### Example usage

	Get-TridionChildItem -Id 'tcm:1-1-2' -ItemTypes 2,32,2048 -Recursive | Select Title

Gets a list of all Folders, Component Templates, and Template Building Blocks within the folder with ID 'tcm:1-1-2' and then outputs their titles.

## Where Used
  
### The Code
  
    function Get-TridionItemUsages([string]$Id)
    {
        $usingfilter = New-Object Tridion.ContentManager.CoreService.Client.UsingItemsFilterData;
        $client = Get-TridionCoreServiceClient;
        return $client.GetList($Id, $usingfilter);
    }
    
### Example usage    
    
    #Get all Schemas
    Get-TridionChildItems -Id "tcm:1-1-2" -ItemTypes 8 | % { Get-TridionItemUsages -Id $_.Id } | Select-Object @{ Name = "Schema"; Expression = { $Schema.Title }}, 
        @{ Expression={$_.Title}; Label="Item Title"}