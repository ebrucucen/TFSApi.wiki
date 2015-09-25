# Copy some TFS build defintions from one project collection to another

#[void][Reflection.Assembly]::LoadWithPartialName("Microsoft.TeamFoundation.Client")
#[void][Reflection.Assembly]::LoadWithPartialName("Microsoft.TeamFoundation.VersionControl.Client")
#[void][Reflection.Assembly]::LoadWithPartialName("Microsoft.TeamFoundation.Build.Client")


function Get-BuildDefinitions2013 {
[CmdletBinding()]
Param ([string]$specBuildName, 
[string]$specProjectName,
[string]$ProcessParam)

Add-Type -Path "C:\Program Files\Common Files\Microsoft Shared\Team Foundation Server\14.0\Microsoft.TeamFoundation.Client.dll"
Add-Type -Path "C:\Program Files\Common Files\Microsoft Shared\Team Foundation Server\14.0\Microsoft.TeamFoundation.VersionControl.Client.dll"
Add-Type -Path "C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\Extensions\afsnyneq.ukw\Microsoft.TeamFoundation.Build.Client.dll"
Add-Type -Path "C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\Extensions\afsnyneq.ukw\Microsoft.TeamFoundation.Build.Common.dll"
Add-Type -Path "C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\Extensions\afsnyneq.ukw\Microsoft.TeamFoundation.Build.Workflow.dll"


#ByPassProxy Hack:
$wc = [System.Net.WebClient]::new()
$wc.UseDefaultCredentials=$true
$wc.Proxy.Credentials = [System.Net.CredentialCache]::DefaultNetworkCredentials

$fileName= "Builds_$(get-date -Format ddMMyyyy_hhmmss).xml"
#Credentials to connect: 
[string]$username=""
$password=  ConvertTo-SecureString '...' -AsPlainText -Force 
[string]$domain=""
$credential =  New-Object System.Net.NetworkCredential($username, $password, $domain)
[string]$tfs13URL="https://asss/tfs/TPC"

#Create TFS Team Project Collection to set credentials:
$tpc= New-Object Microsoft.TeamFoundation.Client.TfsTeamProjectCollection($tfs13URL,$credential)
write-host "AuthorizedIdentity: $($tpc.AuthorizedIdentity)"

#Connect to TFS:
$tfs13 = [Microsoft.TeamFoundation.Client.TeamFoundationServerFactory]::GetServer($tfs13url)
try
    {
        $buildServer13 = $tfs13.GetService([Microsoft.TeamFoundation.Build.Client.IBuildServer])

        if ($specBuildName -eq ""){
            $spec=$buildServer13.CreateBuildDefinitionSpec($specProjectName)
        }else
        {
            $spec=$buildServer13.CreateBuildDefinitionSpec($specProjectName, $specBuildName)
        }
        $buildDetails13 = $buildServer13.QueryBuildDefinitions($spec)
          

       [xml]$xmlBuildDefinitions= New-Object System.Xml.XmlDocument       
        $xmlBuildDefinitions.LoadXml("<Builds></Builds>")

        $xmlRootElt=$xmlBuildDefinitions.CreateElement("Project")
        # Creation of an attribute in the principal node
        $xmlAtt = $xmlBuildDefinitions.CreateAttribute("Name")
        $xmlAtt.Value = $specProjectName
        $xmlRootElt.Attributes.Append($xmlAtt)
        # Add the node to the document

        foreach( $build in $buildDetails13.Definitions){

            $process=[Microsoft.TeamFoundation.Build.Workflow.WorkflowHelpers]::DeserializeProcessParameters($build.ProcessParameters)
            
            if ($process.RunCodeAnalysis.value__ -eq 1) 
            {
                #$process.RunCodeAnalysis.value__ = 2}                                                                
                $xmlSubText=$xmlBuildDefinitions.CreateTextNode($build.Name)
                $xmlSubElt.AppendChild($xmlSubText)
                $xmlElt.AppendChild($xmlSubElt)
                $xmlRootElt.AppendChild($xmlElt)
            
            }
        }
        $xmlBuildDefinitions.LastChild.AppendChild($xmlRootElt);
        $xmlBuildDefinitions.Save("d:\$fileName")
    }
catch{
    write-host $_.exception
}
}
        $specProjectName="Sandpiper"
        #$specBuildName="CI_15.0700"
        $specBuildName=""
        $ProcessParam= "delete"

Get-BuildDefinitions2013 $specBuildName  $specProjectName $ProcessParam