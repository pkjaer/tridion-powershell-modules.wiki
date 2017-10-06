## Get List of All Users

To get a list of all users name, use the following command

`Get-TridionUser | Select Title`

Which will output

    Title                   
    -----                   
    PETER-LAPTOP\Peter      
    peter-laptop\tridionuser
    PETER-LAPTOP\Nobody 

## Get Current User 

Get the name of the user currently being used by the script with the following command

`Get-TridionUser -Current | Select Title`

Which will output

    Title                   
    -----                   
    peter-laptop\tridionuser

## Get list of users and their groups

### The Code
    function Get-GroupMembershipSummaryAlternative()
    {
        $result = @();
        $users = Get-TridionUsers -ExpandProperties;

        foreach ($user in $users)
        {
            $groups = $user.GroupMemberships | Select-Object Group -ExpandProperty Group | Select-Object IdRef,Title;
            $entry = New-Object PSObject;
            $entry | Add-Member -MemberType NoteProperty -Name "Name" -Value $user.Title;
            $entry | Add-Member -MemberType NoteProperty -Name "IsAdmin" -Value ($user.Privileges -eq 1);
            $entry | Add-Member -MemberType NoteProperty -Name "Groups" -Value @($groups);

            $result += $entry;
        }

        return $result;
    }
