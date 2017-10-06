## Introduction - TODO

## Explanation - TODO

## The Logic - TODO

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