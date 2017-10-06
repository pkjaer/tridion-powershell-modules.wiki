    Set-StrictMode -Version Latest
    Import-Module Tridion-CoreService
    
    function Get-TridionItems
    {
        [CmdletBinding(SupportsShouldProcess, ConfirmImpact='Medium')]
        Param(
    			# The name of the new Group. This is displayed to end-users.
                [Parameter(Mandatory=$true, ValueFromPipeline=$true, ValueFromPipelineByPropertyName=$true)]
    			[ValidateNotNullOrEmpty()]
                [string]$Id,
                
    			# The description of the new Group. Generally used to indicate the purpose of the group. 
                [Parameter(ValueFromPipelineByPropertyName=$true)]
                [string]$Description,
			
    			# A list of URIs for the Publications in which the new Group applies.
    			[Parameter(ValueFromPipelineByPropertyName=$true)]
    			[int[]]$ItemTypes,
    			
    			# A list of URIs for the existing Groups that the new Group should be a part of.
    			[Parameter(ValueFromPipelineByPropertyName=$true)]
    			[string[]]$MemberOf
        )
    
        $filter = New-Object Tridion.ContentManager.CoreService.Client.OrganizationalItemItemsFilterData
        $filter.ItemTypes = $ItemTypes;
        $filter.Recursive = 1
    
        $client = Get-TridionCoreServiceClient
        return $client.GetList($Id, $filter);
    } 
    
    
    function Get-TridionItemUsages
    {
        [CmdletBinding(SupportsShouldProcess, ConfirmImpact='Medium')]
        Param(
    			# The name of the new Group. This is displayed to end-users.
                [Parameter(Mandatory=$true, ValueFromPipeline=$true, ValueFromPipelineByPropertyName=$true)]
    			[ValidateNotNullOrEmpty()]
                [string]$Id
        )
    
        $usingfilter = New-Object Tridion.ContentManager.CoreService.Client.UsingItemsFilterData
        
        $client = Get-TridionCoreServiceClient
        return $client.GetList($Id, $usingfilter);
    }
    
    
    
    #Get all Schemas
    Get-TridionItems -Id "tcm:1-1-2" -ItemTypes 8 | % { Get-TridionItemUsages -Id $_.Id } | Select-Object @{ Name = "Schema"; Expression = { $Schema.Title }}, 
        @{ Expression={$_.Title}; Label="Item Title"}