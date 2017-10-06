## Getting a list of items ##
This function returns a list of items within a given organizational item, optionally recursively and filtered by item types.

### The Code
	function Get-TridionChildItem([string]$Id, [int[]]$ItemType, [switch]$Recursive, [switch]$ExpandProperties)
	{
		$client = Get-TridionCoreServiceClient;
		$filter = new-object Tridion.ContentManager.CoreService.Client.OrganizationalItemItemsFilterData;
		$filter.ItemTypes = $itemType;
		$filter.Recursive = $Recursive;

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
  
    function Get-TridionItemUsage([string]$Id)
    {
        $usingfilter = New-Object Tridion.ContentManager.CoreService.Client.UsingItemsFilterData;
        $client = Get-TridionCoreServiceClient;
        return $client.GetList($Id, $usingfilter) | Get-TridionItem;
    }
    
### Example usage    
    
    Get-TridionChildItem -Id "tcm:1-1-2" -ItemType 8 `
        | Foreach-Object { Get-TridionItemUsage -Id $_.Id } `
        | Select-Object @{ Name = "Schema"; Expression = { $_.Schema.Title }}, `
            @{ Label="Item Title"; Expression={$_.Title}}