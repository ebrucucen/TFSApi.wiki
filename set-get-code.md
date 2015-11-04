
function Get-SourceCode { 
[CmdletBinding()]
param( [string] $fileName,
[Microsoft.TeamFoundation.VersionControl.Client.VersionControlServer]$VCS10,
[string] $WorkspaceName,
[string] $WorkspaceDescription,
[bool] $autoDeleteCreate)
try
    { 
        #Get XML File
        [xml]$xmlMappings= New-Object System.Xml.XmlDocument
        $xmlMappings.Load($fileName)

        #Iterate through each collection
        foreach($collection in $xmlMappings.Collection){

            #$WorkspaceName=$xmlMappings.Collection.Root.WorkspaceName
            #$WorkspaceDescription=$xmlMappings.Collection.Root.WorkspaceDescription
            $workingDirectory= Join-path -Path $xmlMappings.Collection.Root.LocalItem $WorkspaceName

            $workspaces=$VCS10.QueryWorkspaces($workspaceName, $VCS10.AuthenticatedUser, [Environment]::MachineName);
            if($autoDeleteCreate ){
                #Delete if Workspace exists, as this is an automated process...
                if ($workspaces.count -gt 0)
                {
                    write-host "Deleting Workspace $workspaceName on $($VCS10.AuthenticatedUser)"
                    $VCS10.DeleteWorkspace($workspaceName, $VCS10.AuthenticatedUser);
                }
                write-host "Creating Workspace $workspaceName on $($VCS10.AuthenticatedUser)"
                $workspace = $VCS10.CreateWorkspace($workspaceName, $VCS10.AuthenticatedUser, $workspaceDescription);
            }
            else
            {
                $workspace=$workspaces[0]
            }


            write-host "Mapping collection $($collection.Name)"
            
            #Iterate through each project
            foreach($project in $collection.Project){
            write-host "Mapping project $($project.Name)"
            foreach($mapping in $project.Mapping){
                $localItem= Join-Path -Path $workingDirectory $mapping.LocalItem
                $workspace.Map($mapping.ServerItem, $localItem);
    
                $resultTime= Measure-Command {
                    #$itemList=Get-ChildItem $localItem
                    #$recursiontype= [Microsoft.TeamFoundation.VersionControl.Client.RecursionType]::Full
                    #$serverpath= $workspace.GetServerItemForLocalItem($LocalItem); 
                    #$itemspecs= new-object -typename Microsoft.TeamFoundation.VersionControl.Client.ItemSpec -ArgumentList $serverpath,$recursiontype ;
                    
                    $result=$workspace.Get([Microsoft.TeamFoundation.VersionControl.Client.VersionSpec]::Latest,[Microsoft.TeamFoundation.VersionControl.Client.GetOptions]::GetAll)
                }
                $resultAlerts=$result.NumConflicts + $result.NumFailures + $result.NumWarnings
                #$resultAlerts
                if ($resultAlerts -eq 0) {
                    Write-host "Get Operation completed without any errors in $($resultTime.ToString()). $($result.NumUpdated) files are updated on workspace folder: $localItem"
                } else {
                    Write-Host "Get Operation completed with errors. Please check errors: $($result.GetFailures)"
                    $global:exitcode = 992
                }
                $overAllResultAlerts+=$resultAlerts 
                $overAllNumberofFiles+=$result.NumUpdated
                $overallResultTime+=$resultTime
               }
            }
        }
        if ($overAllResultAlerts -eq 0) {
            Write-host "All Get Operation completed without any errors in $($overallResultTime.ToString()). $overAllNumberofFiles files are updated on workspace: $($workspace.name)" 
            $result=$versionControlServer10.DeleteWorkspace($WorkspaceName, $versionControlServer10.AuthenticatedUser)
            if($result -eq $true) {Write-host "Deleted workspace $WorkspaceName on $workingDirectory"}
            $global:exitcode=0}
        else {
            Write-Host "Get Operation completed with errors. Please check errors: $($result.GetFailures)"
            $global:exitcode= 991}

            $overallResultTime.ToString()                       
    }
    catch
    {
        $global:exitcode= 990
        return $_.exception
    }


}
function Set-SourceCode {
[CmdletBinding()]
param( [string] $fileName,
[Microsoft.TeamFoundation.VersionControl.Client.VersionControlServer]$VCS13,
[string] $WorkspaceName,
[string] $WorkspaceDescription,
[bool] $autoDeleteCreate
)
         #Get XML File
        [xml]$xmlMappings= New-Object System.Xml.XmlDocument
        $xmlMappings.Load($fileName)

        $workingDirectory= Join-Path -Path $xmlMappings.Collection.Root.LocalItem  $workspaceName

        $workspaces=$VCS13.QueryWorkspaces($workspaceName, $VCS13.AuthenticatedUser, [Environment]::MachineName);
        #Expected behavior is no workspaces exist
        if ($workspaces.count -eq 0){
                $workspace = $VCS13.CreateWorkspace($workspaceName, $vcs13.AuthenticatedUser, $workspaceDescription);}
        else {
            if($autoDeleteCreate) { 
                    #Delete if Workspace exists, as this is an automated process...
                    #TODO: Check this delete removes pending changes?
                    $vcs13.DeleteWorkspace($workspaceName, $vcs13.AuthenticatedUser);
                    write-host "$workspaceName workspace Deleted"
                    $workspace = $VCS13.CreateWorkspace($workspaceName, $vcs13.AuthenticatedUser, $workspaceDescription);
                }
            else
            {
                    #$global:exitCode= 989
                    #throw [Exception] "$workspaceName already exists"
                    #or pick the first
                    $workspace=$workspaces[0]}
        }
    
        #Iterate through each collection
        foreach($collection in $xmlMappings.Collection){
            write-host "Mapping collection $($collection.Name)"

            #Iterate through each project
            foreach($project in $collection.Project){
            write-host "Mapping project $($project.Name)"
            foreach($mapping in $project.Mapping){
                $localItem= Join-Path -Path $workingDirectory $mapping.LocalItem
                $TFIgnoreFile= New-Item -Path $localItem -Name ".tfignore" -ItemType File
                Add-Content -Path $TFIgnoreFile.FullName -Value "# Do not ignore .dll files in this folder nor in any of its sub-folders"
                Add-Content -Path $TFIgnoreFile.FullName -Value "!*.dll"
                    
                $workspace.Map($mapping.ServerItem, $localItem);
               }
            }
         
        }
        
        # Determine whether the user has check-in permissions.
        if (!$workspace.HasCheckInPermission)
        {
                throw new [SecurityException](String.Format("{0} does not have check-in permission for workspace {1}", $workspace.VersionControlServer.AuthorizedUser,$workspace.DisplayName));
                $global:exitcode= 995
        }
                        
        
        try{
            
                if (Test-Path($workingDirectory)){
                    $workspace.PendAdd($workingDirectory, $true)
                    #Create a list of pending changes.
                    $recursiontype= [Microsoft.TeamFoundation.VersionControl.Client.RecursionType]::Full
                    $pendingAdds = $workspace.GetPendingChanges()
                    #Write-host "PendingAdds.Count $($pendingAdds.Count)"
                    
                    $workspace.Folders | %{
                        $resultTime= Measure-Command {
                            $serverpath= $workspace.GetServerItemForLocalItem($_.LocalItem); 
                            $itemspecs= new-object -typename Microsoft.TeamFoundation.VersionControl.Client.ItemSpec -ArgumentList $serverpath,$recursiontype ;
                            $workspace.GetPendingChangesWithCandidates($itemspecs, $true,[ref] $pendingAdds)
                            #Write-host "PendingAdds.Count $($pendingAdds.Count)"
                            #Enumerate the pending changes
                            #$pendingAdds | foreach {write-host "`t $($PSItem.LocalItem) : $($PSItem.ChangeType))"}
                            $pendingAdds | %{$workspace.PendAdd($PSItem.LocalItem)}
                            #Check in the items that you added.
                            #TODO : initial checkin comment missing: 
                            $NumberofFiles= $($workspace.GetPendingChanges()).Count
                            $changesetForAdd = $workspace.CheckIn($workspace.GetPendingChanges(), "Initial automated check in for $serverpath.")
                            }
                            write-host "Checked in changeset $changesetForAdd for $($_.LocalItem) in $resultTime.ToString() for $NumberofFiles files."

                    }
                }
        }
        catch [System.IO.IOException]
        {
            Write-host "Error writing $($_.exception) : $workingDirectory"
            $global:exitcode= 994
        }
        catch [Microsoft.TeamFoundation.VersionControl.Client.VersionControlException]
        {
            $listofPaths= @();
            $listofPaths += ($($workspace.Folders).localItem)
            $conflicts= $workspace.QueryConflicts($listofPaths,$true)
            if ($conflicts){
                Write-Host "Error: There are conflicts, please resolve first"
                Write-Host "`t Localpath -- Status -- Conflict Type " 
                $workspace.QueryConflicts($listofPaths,$true) | %{Write-Host "`t $($_.localpath) -- $($_.status) -- $($_.type) " }
                }
            Write-host "Error writing $($_.exception) "
            $global:exitcode= 993
        }
        finally{
          $result=$versionControlServer13.DeleteWorkspace($WorkspaceName, $versionControlServer13.AuthenticatedUser)
          if($result -eq $true) {Write-host "Deleted workspace $WorkspaceName on $workingDirectory"}}
}
function Main{

#cls

try{

    #ByPassProxy Hack:
    $wc = [System.Net.WebClient]::new()
    $wc.UseDefaultCredentials=$true
    $wc.Proxy.Credentials = [System.Net.CredentialCache]::DefaultNetworkCredentials
    
    #Import Common TFS Module
    $tfsModule="$PSScriptRoot\Module\tfs2013.psm1"
    Import-Module $tfsModule -Force

    #"tfs2013 stuff "
    "-"*100
    $tfsCollectionPath="https://tfspaasnet.axa-cloud.com/tfs/DPTST"
    $tfs13Collection=Get-TeamProjectCollection -CollectionUrl:$tfsCollectionPath
    $versionControlServer13=Get-TfsVersionControlServer -TfsCollection:$tfs13Collection
    "VCS13.AuthorizedIdentity.DisplayName: $($versionControlServer13.AuthorizedIdentity.DisplayName)"
    "-"*100
    
    #"tfs2010 stuff "
    "-"*100
    Add-Type -AssemblyName "Microsoft.TeamFoundation.VersionControl.Client, Version=10.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a, processorArchitecture=MSIL"
    $tfsServer10Uri="http://192.168.100.1:8080/tfs/defaultcollection"
    $tfs10Uri = New-object Uri($tfsServer10Uri)
    $teamProjectCollection = [Microsoft.TeamFoundation.Client.TfsTeamProjectCollectionFactory]::GetTeamProjectCollection($tfs10Uri)
    $versionControlServer10 = $teamProjectCollection.GetService([Type]"Microsoft.TeamFoundation.VersionControl.Client.VersionControlServer")
    "VCS10.AuthorizedIdentity.DisplayName: $($versionControlServer10.AuthorizedIdentity.DisplayName)"
    "-"*100
    
    #Source Code Function related parameters:
    $fileName= "D:\projects\ps1\Golden\ProjectMapping3.xml"
    $timeStamp = get-date -Format dd_hhmm
    $workspaceName = "Auto_$timestamp"
    $workspaceDescription = "For automation $timestamp"
    
    Get-SourceCode -fileName $fileName -VCS10 $versionControlServer10 -WorkspaceName $workspaceName -WorkspaceDescription $workspaceDescription -autoDeleteCreate $true
    if ($global:exitcode -eq 0){
        Set-SourceCode -fileName $fileName -VCS13 $versionControlServer13 -WorkspaceName $workspaceName -WorkspaceDescription $workspaceDescription -autoDeleteCreate $false
      }
}
catch{
    $global:exitcode= 990
    write-host $_.exception
}
}
Main 
<?xml version="1.0"?>
<Collection Name="DefaultCollection">
<Root>
<WorkspaceName>AutomatedMigration_20151103</WorkspaceName>
<WorkspaceDescription>For Automated Migration</WorkspaceDescription>
<ServerItem>$/</ServerItem>
<LocalItem>D:\SRC\</LocalItem>
</Root>
<Project Name="SandPiper.Services">
<Mapping>
    <ServerItem>$/Sandpiper.Services/Dev/15.0700</ServerItem>
    <LocalItem>\Sandpiper.Services\Dev\15.0700</LocalItem>
</Mapping>
</Project>
<Project Name="SandPiper.Components">
<Mapping>
    <ServerItem>$/Sandpiper.Components/Dev/15.0800</ServerItem>
    <LocalItem>\Sandpiper.Components\Dev\15.0800</LocalItem>
</Mapping>
</Project>
<Project Name="ConfigManagement">
<Mapping>
    <ServerItem>$/ConfigManagement/Main/Projects</ServerItem>
    <LocalItem>\ConfigManagement\Main\Projects</LocalItem>
</Mapping>
</Project>
</Collection>
##############################################################################
##
##  Sanjiv Acharya 2014 ALM
##  
##############################################################################

#VS2013
#$refAssembliesV2 = "C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\IDE\ReferenceAssemblies\v2.0"
#$refAssembliesV4dot5 = "C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\IDE\ReferenceAssemblies\v4.5"

#VS2013
#$refAssembliesV2 = "C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\IDE\ReferenceAssemblies\v2.0"
#$refAssembliesV4dot5 = "C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\IDE\ReferenceAssemblies\v4.5"

$refAssembliesV2 = "C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\Extensions\afsnyneq.ukw\"

Add-Type -Path "$refAssembliesV2\Microsoft.TeamFoundation.Client.dll"
Add-Type -Path "$refAssembliesV2\Microsoft.TeamFoundation.Common.dll"
#Add-Type -Path "$refAssembliesV2\Microsoft.TeamFoundation.dll"
Add-Type -Path "$refAssembliesV2\Microsoft.TeamFoundation.TestManagement.Client.dll"
Add-Type -Path "$refAssembliesV2\Microsoft.TeamFoundation.WorkItemTracking.Client.dll"
Add-Type -Path "$refAssembliesV2\Microsoft.TeamFoundation.VersionControl.Client.dll"
Add-Type -Path "$refAssembliesV2\Microsoft.TeamFoundation.Build.Client.dll"
#Add-Type -Path "$refAssembliesV4dot5\Microsoft.TeamFoundation.ProjectManagement.dll"

Add-Type -Path "$refAssembliesV2\Microsoft.TeamFoundation.VersionControl.Client.dll"
#Add-Type -Path "$refAssembliesV4dot5\Microsoft.TeamFoundation.ProjectManagement.dll"

function Get-TeamProjectCollection {
                param(
                [string]$CollectionUrl
                )
    if ($CollectionUrl -ne "")
    {
        #if collection is passed then use it and select all projects
        $tfs = [Microsoft.TeamFoundation.Client.TfsTeamProjectCollectionFactory]::GetTeamProjectCollection($CollectionUrl)
    }
    else
    {
        #if no collection specified, open project picker to select it via gui
        $picker = New-Object Microsoft.TeamFoundation.Client.TeamProjectPicker([Microsoft.TeamFoundation.Client.TeamProjectPickerMode]::NoProject, $false)
        $dialogResult = $picker.ShowDialog()
        if ($dialogResult -ne "OK")
        {
            #exit
        }
        $tfs = $picker.SelectedTeamProjectCollection
    }
    Return $tfs
}
                
function Get-TfsCommonStructureService {
                Param(
                                [Microsoft.TeamFoundation.Client.TfsTeamProjectCollection] $TfsCollection
       )
    Return $TfsCollection.GetService("Microsoft.TeamFoundation.Server.ICommonStructureService3")
}

function Get-TfsWorkItemStore {
                   Param(
       [Microsoft.TeamFoundation.Client.TfsTeamProjectCollection] $TfsCollection,
       [switch] $refresh
       )
       If ($global:TfsWorkItemStoreCache -eq $null -or $refresh -eq $true)
       {
       $global:TfsWorkItemStoreCache= $TfsCollection.GetService([Microsoft.TeamFoundation.WorkItemTracking.Client.WorkItemStore])
       }
    Return $global:TfsWorkItemStoreCache
}

function Get-TfsVersionControlServer {
                Param(
    [Microsoft.TeamFoundation.Client.TfsTeamProjectCollection] $TfsCollection
    )
    Return $TfsCollection.GetService("Microsoft.TeamFoundation.VersionControl.Client.VersionControlServer")
}

function Get-TfsProjectProcessConfigurationService {
    Param(
                [Microsoft.TeamFoundation.Client.TfsTeamProjectCollection] $TfsCollection
               )
    return $TfsCollection.GetService([Microsoft.TeamFoundation.ProcessConfiguration.Client.ProjectProcessConfigurationService]);
}

function Get-TfsTeamSettingsConfigurationService {
    Param(
    [Microsoft.TeamFoundation.Client.TfsTeamProjectCollection] $TfsCollection
    )
    return $TfsCollection.GetService([ Microsoft.TeamFoundation.ProcessConfiguration.Client.TeamSettingsConfigurationService]);
}

Export-ModuleMember -function Get-TeamProjectCollection, Get-TfsCommonStructureService,Get-TfsWorkItemStore, Get-TfsVersionControlServer, Get-TfsProjectProcessConfigurationService, Get-TfsTeamSettingsConfigurationService
