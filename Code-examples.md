## Getting a list of items ##
This function returns a list of items within a given organizational item, optionally recursively and filtered by item types.

	function Get-TridionChildItem([string]$Id, [int[]]$ItemTypes, [switch]$Recursive)
	{
		$client = Get-TridionCoreServiceClient;
		$filter = new-object Tridion.ContentManager.CoreService.Client.OrganizationalItemItemsFilterData;
		$filter.ItemTypes = $itemTypes;
		$filter.Recursive = $true;
		return $client.GetList($id, $filter) | Get-TridionItem;
		$client.Close();
	}

## Duplicate Multimedia File Names

This function returns a list of all Multimedia Components that have the same filenames as at least one other Component. It looks recursively within the given folder.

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