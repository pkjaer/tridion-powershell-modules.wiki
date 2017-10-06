## Getting a list of items ##
This function returns a list of items within a given organizational item, optionally recursively and filtered by item types.

### The code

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

## Duplicate Multimedia File Names

This function returns a list of all Multimedia Components that have the same filenames as at least one other Component. It looks recursively within the given folder.

### The code

    function Get-DuplicateFileNames($Folder)
    {
        $imageComponents = Get-TridionChildItem -Id $Folder -ItemTypes 16 -Recursive | ? { $_.ComponentType -eq 'Multimedia'};

        $duplicates = New-Object 'system.collections.generic.dictionary[string,object]'

        foreach($comp in $imageComponents)
        {
            $mm = [Tridion.ContentManager.CoreService.Client.ComponentData]$comp;
            $fileName = $mm.BinaryContent.FileName.ToLowerInvariant();

            if ($duplicates.ContainsKey($fileName))
            {
                $duplicates[$fileName] += $mm;
            }
            else
            {
                $duplicates.Add($fileName, @($mm));
            }
        }

        return $duplicates.Values | Where-Object { $_.Count -gt 1 };
    }

### Example usage

	Get-DuplicateFileNames -Folder 'tcm:1-1-2'

Outputs a list of Multimedia Components that have duplicate file names and are located within the folder with ID 'tcm:1-1-2'.