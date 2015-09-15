Welcome to the TFSApi_GetBuildDefinition wiki!
# Copy some TFS build defintions from one project collection to another

[void][Reflection.Assembly]::LoadWithPartialName("Microsoft.TeamFoundation.Client")
[void][Reflection.Assembly]::LoadWithPartialName("Microsoft.TeamFoundation.VersionControl.Client")
[void][Reflection.Assembly]::LoadWithPartialName("Microsoft.TeamFoundation.Build.Client")

$tfs10Url = "http://server:/tfs/defaultcollection"
$tfs10 = [Microsoft.TeamFoundation.Client.TeamFoundationServerFactory]::GetServer($tfs10Url)

try
    {
        $buildServer10 = $tfs10.GetService([Microsoft.TeamFoundation.Build.Client.IBuildServer])
        #$buildServer13 = $tfs13.GetService([Microsoft.TeamFoundation.Build.Client.IBuildServer])
        $spec=$buildserver10.CreateBuildDefinitionSpec("Sandpiper")
        $buildDetails10 = $buildServer10.QueryBuildDefinitions($spec)
        

       [xml]$xmlBuildDefinitions= New-Object System.Xml.XmlDocument
        #$xmlBuildDefinitions.LoadXml("<?xml version=`"1.0`" encoding=`"utf-8`"?><Builds></Builds>")
        $xmlBuildDefinitions.LoadXml("<Builds></Builds>")

        $xmlRootElt=$xmlBuildDefinitions.CreateElement("Project")
        # Creation of an attribute in the principal node
        $xmlAtt = $xmlBuildDefinitions.CreateAttribute("Name")
        $xmlAtt.Value = "Sandpiper"
        $xmlRootElt.Attributes.Append($xmlAtt)
        # Add the node to the document
        

    }
catch{
    write-host $_.exception
}

foreach( $builds in $buildDetails10)
{
        Write-Host "Found $($builds.Definitions.count) number of builds"
        for ([int] $i=0;$i -le 10;$i++){
            $xmlElt= $xmlBuildDefinitions.CreateElement("Build")

            $xmlSubElt=$xmlBuildDefinitions.CreateElement("Name")
            $xmlSubText=$xmlBuildDefinitions.CreateTextNode($build.Definitions[$i].Name)
            $xmlSubElt.AppendChild($xmlSubText)
            $xmlElt.AppendChild($xmlSubElt)

            $xmlSubElt=$xmlBuildDefinitions.CreateElement("Description")
            $xmlSubText=$xmlBuildDefinitions.CreateTextNode($build.Definitions[$i].Description)
            $xmlSubElt.AppendChild($xmlSubText)
            $xmlElt.AppendChild($xmlSubElt)

            $xmlSubElt=$xmlBuildDefinitions.CreateElement("Enabled")
            $xmlSubText=$xmlBuildDefinitions.CreateTextNode($build.Definitions[$i].Enabled)
            $xmlSubElt.AppendChild($xmlSubText)
            $xmlElt.AppendChild($xmlSubElt)

            $xmlSubElt=$xmlBuildDefinitions.CreateElement("WorkspaceMappings")
            foreach ($mapping in $build.Definitions[$i].Workspace.Mappings)
            {
                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("Depth")
                $xmlSubSubText= $xmlBuildDefinitions.CreateTextNode($mapping.Depth)
                $xmlSubSubElt.AppendChild($xmlSubSubText)
                $xmlSubElt.AppendChild($xmlSubSubElt)

                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("LocalItem")
                $xmlSubSubText= $xmlBuildDefinitions.CreateTextNode($mapping.LocalItem)
                $xmlSubSubElt.AppendChild($xmlSubSubText)
                $xmlSubElt.AppendChild($xmlSubSubElt)

                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("ServerItem")
                $xmlSubSubText= $xmlBuildDefinitions.CreateTextNode($mapping.ServerItem)
                $xmlSubSubElt.AppendChild($xmlSubSubText)
                $xmlSubElt.AppendChild($xmlSubSubElt)

                $xmlSubSubElt=$xmlBuildDefinitions.CreateElement("MappingType")
                $xmlSubSubText= $xmlBuildDefinitions.CreateTextNode($mapping.MappingType)
                $xmlSubSubElt.AppendChild($xmlSubSubText)
                $xmlSubElt.AppendChild($xmlSubSubElt)
            }

            $xmlElt.AppendChild($xmlSubElt)

            $xmlSubElt=$xmlBuildDefinitions.CreateElement("FullPath")
            $xmlSubText=$xmlBuildDefinitions.CreateTextNode($build.Definitions[$i].FullPath)
            $xmlSubElt.AppendChild($xmlSubText)
            $xmlElt.AppendChild($xmlSubElt)
            
            
            $xmlSubElt=$xmlBuildDefinitions.CreateElement("ContinuousIntegrationType")
            $xmlSubText=$xmlBuildDefinitions.CreateTextNode($build.Definitions[$i].ContinuousIntegrationType)
            $xmlSubElt.AppendChild($xmlSubText)
            $xmlElt.AppendChild($xmlSubElt)
            
            
            $xmlSubElt=$xmlBuildDefinitions.CreateElement("RetentionPolicyList")
            foreach ($retentionPolicy in $build.Definitions[$i].RetentionPolicyList){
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
            $xmlSubText=$xmlBuildDefinitions.CreateTextNode($build.Definitions[$i].ProcessParameters.ToString())
            $xmlSubElt.AppendChild($xmlSubText)
            $xmlElt.AppendChild($xmlSubElt)

            $xmlSubElt=$xmlBuildDefinitions.CreateElement("Process")
            foreach ($processItem in $build.Definitions[$i].Process){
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
            $xmlBuildDefinitions.Save("d:\test10.xml")
        }
                 
}