## Introduction
This script will fetch the Access Rights of all users in CMS across all publications. This script at the moment will display the Access Rights in a Grid View on screen but can be amended to export them as a CSV file as well

## Explanation
There are scenario where you may need to get the access right of a user or all user on a specific or multiple publication. This can be achieved using the CME but is a frustrating labourious process. This script is intended to minimize this effort through the quick powershell script execution.

## The Logic
The Logic is described as below:
- First you will setup the Tridion Core Service Powershell custom module as described in this Git Hub Wiki Landing page
- Setup the Tridion Core Service to the desired CMS instance using the `Set-TridionCoreServiceSettings` command
- `$publications = Get-TridionPublications -ExpandProperties` - Get all Tridion publications with its properties are all expanded for use
- Loop through all the publications and then for each publication, loop through all group names and their corresponding ACLs
- Create a powershell object of this matrix of publication, their groups and ACLs and export to a Grid View or may choose to write to an Excel File. 

## The Code

    $publications = Get-TridionPublications -ExpandProperties

    $acls = @();

    foreach($p in $publications) 
    {

        $groupNames = foreach ($g in $p.AccessControlList.AccessControlEntries) 
                      {

                        $rightsInfo = New-Object psobject

                        $rightsInfo | Add-Member -MemberType NoteProperty -Name "GroupName" -Value $g.Trustee.Title

                        $rightsInfo | Add-Member -MemberType NoteProperty -Name "ACL" -Value $g.AllowedRights 

                        $rightsInfo                    

                      }

        $entry  = New-Object psObject 

        $entry | Add-Member -MemberType NoteProperty -Name "PubName" -Value $p.Title 

        $entry | Add-Member -MemberType NoteProperty -Name "Groups" -Value $groupNames

        Write-Output $entry

        $acls += $entry
    }

    $acls | Select-Object PubName, Groups -ExpandProperty Groups | Select-Object PubName, GroupName, ACL | ogv