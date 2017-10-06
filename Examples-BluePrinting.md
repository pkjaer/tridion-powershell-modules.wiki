## Create a standard BluePrint

### The Code

    Write-Output "Creating standard BluePrint structure..."
    Write-Output "Creating 000 Empty Root..."

    $rootPub = (New-TridionPublication -Title '000 Empty Root');
    $rootId = $rootPub.Id.ToString();

    Write-Output "Creating root Structure Group..."
    New-TridionItem -ItemType 4 -Title 'Root' -Parent $rootId | Out-Null;

    Write-Output "Creating general folder structure..."
    $rootFolderId = $rootPub.RootFolder.IdRef;
    New-TridionItem -ItemType 2 -Title '_System' -Parent $rootFolderId | Out-Null;
    New-TridionItem -ItemType 2 -Title 'Content' -Parent $rootFolderId | Out-Null;
    New-TridionItem -ItemType 2 -Title 'Schemas' -Parent $rootFolderId | Out-Null;
    New-TridionItem -ItemType 2 -Title 'Templates' -Parent $rootFolderId | Out-Null;

    Write-Output "Creating 100 Schemas..."
    $schemasId = (New-TridionPublication -Title '100 Schemas' -Parents @($rootId)).Id.ToString();

    Write-Output "Creating 200 Content..."
    $contentId = (New-TridionPublication -Title '200 Content' -Parents @($schemasId)).Id.ToString();
    Write-Output "Creating 200 Design..."
    $designId = (New-TridionPublication -Title '200 Design' -Parents @($schemasId)).Id.ToString();

    Write-Output "Creating 300 Translation - Danish..."
    $danishId = (New-TridionPublication -Title '300 Translation - Danish' -Parents @($contentId)).Id.ToString();
    Write-Output "Creating 300 Translation - Dutch..."
    $dutchId = (New-TridionPublication -Title '300 Translation - Dutch' -Parents @($contentId)).Id.ToString();

    Write-Output "Creating 400 Website Root..."
    $websiteRootId = (New-TridionPublication -Title '400 Website Root' -Parents @($contentId, $designId)).Id.ToString();

    Write-Output "Creating 500 Website 01..."
    $website1Id = (New-TridionPublication -Title '500 Website 01' -Parents @($websiteRootId)).Id.ToString();

    Write-Output "Creating 600 Website 01 - Danish..."
    New-TridionPublication -Title '600 Website 01 - Danish' -Parents @($danishId, $website1Id) | Out-Null;
    Write-Output "Creating 600 Website 01 - Dutch..."
    New-TridionPublication -Title '600 Website 01 - Dutch' -Parents @($dutchId, $website1Id) | Out-Null;

    Write-Output "Completed."

### What it does

This will create the following BluePrint structure:

![Standard BluePrint](https://i.imgur.com/r9mHERD.png)
