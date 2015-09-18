function Set-BuildDefinition()
{
param([string] $buildsFileName, 
[string] $BuildControllerName,
[string] $username,
[string] $password,
[string] $domain,
[string] $tfs13URL)

$TFS13Object= Get-TFS 
Add-Type -Path "C:\Program Files\Common Files\Microsoft Shared\Team Foundation Server\14.0\Microsoft.TeamFoundation.Client.dll"
Add-Type -Path "C:\Program Files\Common Files\Microsoft Shared\Team Foundation Server\14.0\Microsoft.TeamFoundation.VersionControl.Client.dll"
Add-Type -Path "C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\Extensions\afsnyneq.ukw\Microsoft.TeamFoundation.Build.Client.dll"
Add-Type -Path "C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\Extensions\afsnyneq.ukw\Microsoft.TeamFoundation.Build.Common.dll"


#ByPassProxy Hack:
$wc = [System.Net.WebClient]::new()
$wc.UseDefaultCredentials=$true
$wc.Proxy.Credentials = [System.Net.CredentialCache]::DefaultNetworkCredentials

#Create TFS Team Project Collection to set credentials:
$tpc= New-Object Microsoft.TeamFoundation.Client.TfsTeamProjectCollection($tfs13URL,$credential)
write-host "AuthorizedIdentity: $($tpc.AuthorizedIdentity)"

#Connect to TFS:
$tfs13 = [Microsoft.TeamFoundation.Client.TeamFoundationServerFactory]::GetServer($tfs13url)
try
    {
        $buildServer13 = $tfs13.GetService([Microsoft.TeamFoundation.Build.Client.IBuildServer])
        
        #Load Build Definition From XML:
        #LoadXML did not work as my file is string essentially...
        [xml]$xmlBuildDefs= New-Object System.Xml.XmlDocument
        $xmlBuildDefs.Load($buildsFileName)
        $projectname=$xmlBuildDefs.Builds.Project.Name
        
        #Iterate through each build
        foreach($item in $xmlBuildDefs.Builds.Project.Build)
        {
            
            $buildDefinition=$buildserver13.CreateBuildDefinition($projectName)
            $buildDefinition.Name = $item.Name
            $TFSBuildControllers =$buildserver13.QueryBuildControllers($buildserver13.CreateBuildControllerSpec("$($CloudBuildController)*", ""))
            if (!$TFSBuildControllers -or !$TFSBuildControllers.Controllers -or $TFSBuildControllers.Controllers.Count -eq 0)
    	    {
		        Write-Host "*********** ERROR ***********"
		        Write-Host "Failed to correctly identify the build controller"
		        exit
	        }
            $buildDefinition.BuildController = $TFSBuildControllers.Controllers[0]
            
            
            $buildDefinition.ContinuousIntegrationType=$item.ContinuousIntegrationType
            $buildDefinition.DefaultDropLocation="\\PRDNPDATA01\drop\dptst"

            $x = $buildDefinition.Workspace.Mappings.Clear()
            foreach($mapping in $item.workspaceMappings.Mappings)
            {
                
                $x = $buildDefinition.Workspace.AddMapping($mapping.ServerItem, $mapping.LocalItem, [Microsoft.TeamFoundation.Build.Client.WorkspaceMappingType]::Map)

            }        
            
            
            $buildProcess=$buildServer13.CreateProcessTemplate($projectName, $item.Process.ServerPath)
            $buildProcess.Description=$item.Process.Description
            $buildProcess.TemplateType=$item.Process.TemplateType
            
            $buildDefinition.Process.CopyFrom($buildProcess)
            $buildDefinition.Process.Save()

            $buildDefinition.ProcessParameters=$item.ProcessParameters
           
            $buildDefinition.Save();   
        
        }
        



    }
catch{
    write-host $buildDefinition.Name
    write-host $_.exception
}

}

Set-BuildDefinition 


$fileName="D:\Builds_18092015_073329.xml"

function Get-TFS ()
{
Add-Type -Path "C:\Program Files\Common Files\Microsoft Shared\Team Foundation Server\14.0\Microsoft.TeamFoundation.Client.dll"
Add-Type -Path "C:\Program Files\Common Files\Microsoft Shared\Team Foundation Server\14.0\Microsoft.TeamFoundation.VersionControl.Client.dll"
Add-Type -Path "C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\Extensions\afsnyneq.ukw\Microsoft.TeamFoundation.Build.Client.dll"
Add-Type -Path "C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\Extensions\afsnyneq.ukw\Microsoft.TeamFoundation.Build.Common.dll"

#Credentials to connect: 
[string]$username="..."
$password=  ConvertTo-SecureString '...' -AsPlainText -Force 
[string]$tfs13URL="..."
[string]$domain="..."
$credential =  New-Object System.Net.NetworkCredential($username, $password, $domain)

#ByPassProxy Hack:
$wc = [System.Net.WebClient]::new()
$wc.UseDefaultCredentials=$true
$wc.Proxy.Credentials = [System.Net.CredentialCache]::DefaultNetworkCredentials

#Create TFS Team Project Collection to set credentials:
$tpc= New-Object Microsoft.TeamFoundation.Client.TfsTeamProjectCollection($tfs13URL,$credential)
write-host "AuthorizedIdentity: $($tpc.AuthorizedIdentity)"

#Connect to TFS:
$tfs13Object = [Microsoft.TeamFoundation.Client.TeamFoundationServerFactory]::GetServer($tfs13url)
$tfs13Object | Add-Member 

 $propertiesToAdd = (
        ('BS', 'Microsoft.TeamFoundation.Build.Client.IBuildServer', 'C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\Extensions\afsnyneq.ukw\Microsoft.TeamFoundation.Build.Common.dll'),
        ('VCS', 'Microsoft.TeamFoundation.VersionControl.Client', 'C:\Program Files\Common Files\Microsoft Shared\Team Foundation Server\14.0\Microsoft.TeamFoundation.VersionControl.Client.dll')
    )
    $tfs13Object=New-Object psobject
    [psobject] $tfs13Object = [Microsoft.TeamFoundation.Client.TeamFoundationServerFactory]::GetServer($tfs13URL)
    $tfs13Object

    foreach ($entry in $propertiesToAdd) {
    
        $tfs13Object |Add-Member -MemberType ScriptProperty -Name $entry[0] -Value { #Get 
                $this.GetService([type]"$($entry[1])")
            } { #Set
                Add-Type -Path "$($entry[2])"
                #C:\Program Files (x86)\Microsoft Visual Studio 10.0\Common7\IDE\ReferenceAssemblies\v2.0\Microsoft.TeamFoundation.Build.Common.dll
                #C:\Program Files (x86)\Microsoft Visual Studio 10.0\Common7\IDE\ReferenceAssemblies\v2.0\Microsoft.TeamFoundation.VersionControl.Client.dll
            }
    }
    return $tfs13Object


}


---
# Copy some TFS build defintions from one project collection to another

#[void][Reflection.Assembly]::LoadWithPartialName("Microsoft.TeamFoundation.Client")
#[void][Reflection.Assembly]::LoadWithPartialName("Microsoft.TeamFoundation.VersionControl.Client")
#[void][Reflection.Assembly]::LoadWithPartialName("Microsoft.TeamFoundation.Build.Client")


Add-Type -Path "C:\Program Files (x86)\Microsoft Visual Studio 10.0\Common7\IDE\ReferenceAssemblies\v2.0\Microsoft.TeamFoundation.Client.dll"
Add-Type -Path "C:\Program Files (x86)\Microsoft Visual Studio 10.0\Common7\IDE\ReferenceAssemblies\v2.0\Microsoft.TeamFoundation.VersionControl.Client.dll"
Add-Type -Path "C:\Program Files (x86)\Microsoft Visual Studio 10.0\Common7\IDE\ReferenceAssemblies\v2.0\Microsoft.TeamFoundation.Build.Client.dll"
Add-Type -Path "C:\Program Files (x86)\Microsoft Visual Studio 10.0\Common7\IDE\ReferenceAssemblies\v2.0\Microsoft.TeamFoundation.Build.Common.dll"



$fileName= "Builds_$(get-date -Format ddMMyyyy_hhmmss).xml"
$tfs10Url = "http://.../tfs/defaultcollection"
$tfs10 = [Microsoft.TeamFoundation.Client.TeamFoundationServerFactory]::GetServer($tfs10Url)
try
    {
        $buildServer10 = $tfs10.GetService([Microsoft.TeamFoundation.Build.Client.IBuildServer])
        
        $spec=$buildserver10.CreateBuildDefinitionSpec("myprojectname")
        $buildDetails10 = $buildServer10.QueryBuildDefinitions($spec)
        # get 15, 11.199 , not 13, not 14. 

        

       [xml]$xmlBuildDefinitions= New-Object System.Xml.XmlDocument
        #$xmlBuildDefinitions.LoadXml("<?xml version=`"1.0`" encoding=`"utf-8`"?><Builds></Builds>")
        $xmlBuildDefinitions.LoadXml("<Builds></Builds>")

        $xmlRootElt=$xmlBuildDefinitions.CreateElement("Project")
        # Creation of an attribute in the principal node
        $xmlAtt = $xmlBuildDefinitions.CreateAttribute("Name")
        $xmlAtt.Value = "myprojectname"
        $xmlRootElt.Attributes.Append($xmlAtt)
        # Add the node to the document
        


        foreach( $builds in $buildDetails10)
        {
            Write-Host "Found $($builds.Definitions.count) number of builds"
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                for ([int] $i=0;$i -le 10;$i++){
            $xmlElt= $xmlBuildDefinitions.CreateElement("Build")

            $xmlSubElt=$xmlBuildDefinitions.CreateElement("Name")
            $xmlSubText=$xmlBuildDefinitions.CreateTextNode($builds.Definitions[$i].Name)
            $xmlSubElt.AppendChild($xmlSubText)
            $xmlElt.AppendChild($xmlSubElt)

            $xmlSubElt=$xmlBuildDefinitions.CreateElement("Description")
            $xmlSubText=$xmlBuildDefinitions.CreateTextNode($builds.Definitions[$i].Description)
            $xmlSubElt.AppendChild($xmlSubText)
            $xmlElt.AppendChild($xmlSubElt)

            $xmlSubElt=$xmlBuildDefinitions.CreateElement("Enabled")
            $xmlSubText=$xmlBuildDefinitions.CreateTextNode($builds.Definitions[$i].Enabled)
            $xmlSubElt.AppendChild($xmlSubText)
            $xmlElt.AppendChild($xmlSubElt)

            $xmlSubElt=$xmlBuildDefinitions.CreateElement("WorkspaceMappings")
            
            
            foreach ($mapping in $builds.Definitions[$i].Workspace.Mappings)
            {
                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("Mappings")

                $xmlSubSubSubElt=$xmlBuildDefinitions.CreateElement("Depth")
                $xmlSubSubSubText= $xmlBuildDefinitions.CreateTextNode($mapping.Depth)
                $xmlSubSubSubElt.AppendChild($xmlSubSubSubText)
                $xmlSubSubElt.AppendChild($xmlSubSubSubElt)

                $xmlSubSubSubElt=$xmlBuildDefinitions.CreateElement("LocalItem")
                $xmlSubSubSubText= $xmlBuildDefinitions.CreateTextNode($mapping.LocalItem)
                $xmlSubSubSubElt.AppendChild($xmlSubSubSubText)
                $xmlSubSubElt.AppendChild($xmlSubSubSubElt)

                $xmlSubSubSubElt=$xmlBuildDefinitions.CreateElement("ServerItem")
                $xmlSubSubSubText= $xmlBuildDefinitions.CreateTextNode($mapping.ServerItem)
                $xmlSubSubSubElt.AppendChild($xmlSubSubSubText)
                $xmlSubSubElt.AppendChild($xmlSubSubSubElt)

                $xmlSubSubSubElt=$xmlBuildDefinitions.CreateElement("MappingType")
                $xmlSubSubSubText= $xmlBuildDefinitions.CreateTextNode($mapping.MappingType)
                $xmlSubSubSubElt.AppendChild($xmlSubSubSubText)
                $xmlSubSubElt.AppendChild($xmlSubSubSubElt)

                $xmlSubElt.AppendChild($xmlSubSubElt)
            }
            
            $xmlElt.AppendChild($xmlSubElt)

            $xmlSubElt=$xmlBuildDefinitions.CreateElement("FullPath")
            $xmlSubText=$xmlBuildDefinitions.CreateTextNode($builds.Definitions[$i].FullPath)
            $xmlSubElt.AppendChild($xmlSubText)
            $xmlElt.AppendChild($xmlSubElt)
            
            
            $xmlSubElt=$xmlBuildDefinitions.CreateElement("ContinuousIntegrationType")
            $xmlSubText=$xmlBuildDefinitions.CreateTextNode($builds.Definitions[$i].ContinuousIntegrationType)
            $xmlSubElt.AppendChild($xmlSubText)
            $xmlElt.AppendChild($xmlSubElt)
            
            
            $xmlSubElt=$xmlBuildDefinitions.CreateElement("RetentionPolicyList")
            foreach ($retentionPolicy in $builds.Definitions[$i].RetentionPolicyList){
                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("BuildDefinition")
                $xmlSubSubText=$xmlBuildDefinitions.CreateTextNode($retentionPolicy.BuildDefinition)
                $xmlSubSubElt.AppendChild($xmlSubSubText)
                $xmlSubElt.AppendChild($xmlSubSubElt)

                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("BuildReason")
                $xmlSubSubText=$xmlBuildDefinitions.CreateTextNode($retentionPolicy.BuildReason)
                $xmlSubSubElt.AppendChild($xmlSubSubText)
                $xmlSubElt.AppendChild($xmlSubSubElt)
            
                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("BuildStatus")
                $xmlSubSubText=$xmlBuildDefinitions.CreateTextNode($retentionPolicy.BuildStatus)
                $xmlSubSubElt.AppendChild($xmlSubSubText)
                $xmlSubElt.AppendChild($xmlSubSubElt)
            
                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("DeleteOptions")
                $xmlSubSubText=$xmlBuildDefinitions.CreateTextNode($retentionPolicy.DeleteOptions)
                $xmlSubSubElt.AppendChild($xmlSubSubText)
                $xmlSubElt.AppendChild($xmlSubSubElt)

                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("NumberToKeep")
                $xmlSubSubText=$xmlBuildDefinitions.CreateTextNode($retentionPolicy.NumberToKeep)
                $xmlSubSubElt.AppendChild($xmlSubSubText)
                $xmlSubElt.AppendChild($xmlSubSubElt)            
            }
            $xmlElt.AppendChild($xmlSubElt)

            $xmlSubElt=$xmlBuildDefinitions.CreateElement("ProcessParameters")
            $xmlSubText=$xmlBuildDefinitions.CreateTextNode($builds.Definitions[$i].ProcessParameters.ToString())
            $xmlSubElt.AppendChild($xmlSubText)
            $xmlElt.AppendChild($xmlSubElt)

            $xmlSubElt=$xmlBuildDefinitions.CreateElement("Process")
            foreach ($processItem in $builds.Definitions[$i].Process){
                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("BuildServer")
                    $xmlSubSubSubElt=$xmlBuildDefinitions.CreateElement("BuildServerVersion")
                    $xmlSubSubSubText=$xmlBuildDefinitions.CreateTextNode($processItem.BuildServer.BuildServerVersion)
                    $xmlSubSubSubElt.AppendChild($xmlSubSubSubText)
                    $xmlSubSubElt.AppendChild($xmlSubSubSubElt)

                    $xmlSubSubSubElt=$xmlBuildDefinitions.CreateElement("TeamFoundationServer")
                    $xmlSubSubSubText=$xmlBuildDefinitions.CreateTextNode($processItem.BuildServer.TeamFoundationServer)
                    $xmlSubSubSubElt.AppendChild($xmlSubSubSubText)
                    $xmlSubSubElt.AppendChild($xmlSubSubSubElt)

                    $xmlSubSubSubElt=$xmlBuildDefinitions.CreateElement("NoCICheckInComment")
                    $xmlSubSubSubText=$xmlBuildDefinitions.CreateTextNode($processItem.BuildServer.NoCICheckInComment)
                    $xmlSubSubSubElt.AppendChild($xmlSubSubSubText)
                    $xmlSubSubElt.AppendChild($xmlSubSubSubElt)

                    $xmlSubSubSubElt=$xmlBuildDefinitions.CreateElement("TeamProjectCollection")
                    $xmlSubSubSubText=$xmlBuildDefinitions.CreateTextNode($processItem.BuildServer.TeamProjectCollection)
                    $xmlSubSubSubElt.AppendChild($xmlSubSubSubText)
                    $xmlSubSubElt.AppendChild($xmlSubSubSubElt)

                $xmlSubElt.AppendChild($xmlSubSubElt)
            
                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("Description")
                $xmlSubSubText=$xmlBuildDefinitions.CreateTextNode($processItem.Description)
                $xmlSubSubElt.AppendChild($xmlSubSubText)
                $xmlSubElt.AppendChild($xmlSubSubElt)
            
                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("Parameters")
                $xmlSubSubText=$xmlBuildDefinitions.CreateTextNode($processItem.Parameters)
                $xmlSubSubElt.AppendChild($xmlSubSubText)
                $xmlSubElt.AppendChild($xmlSubSubElt)
            
                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("ServerPath")
                $xmlSubSubText=$xmlBuildDefinitions.CreateTextNode($processItem.ServerPath)
                $xmlSubSubElt.AppendChild($xmlSubSubText)
                $xmlSubElt.AppendChild($xmlSubSubElt)

                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("SupportedReasons")
                $xmlSubSubText=$xmlBuildDefinitions.CreateTextNode($processItem.SupportedReasons)
                $xmlSubSubElt.AppendChild($xmlSubSubText)
                $xmlSubElt.AppendChild($xmlSubSubElt)

                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("TeamProject")
                $xmlSubSubText=$xmlBuildDefinitions.CreateTextNode($processItem.TeamProject)
                $xmlSubSubElt.AppendChild($xmlSubSubText)
                $xmlSubElt.AppendChild($xmlSubSubElt)

                
                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("TemplateType")
                $xmlSubSubText=$xmlBuildDefinitions.CreateTextNode($processItem.TemplateType)
                $xmlSubSubElt.AppendChild($xmlSubSubText)
                $xmlSubElt.AppendChild($xmlSubSubElt)
            }
            $xmlElt.AppendChild($xmlSubElt)
            $xmlRootElt.AppendChild($xmlElt)
           
            $xmlBuildDefinitions.LastChild.AppendChild($xmlRootElt);
            $xmlBuildDefinitions.Save("d:\$fileName")
        }
               
        }

    }
catch{
    write-host $_.exception
}
