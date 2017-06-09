Assuming latest version is 2.3.0

1. Install the latest NuGet package
`Install-Package Microsoft.ApplicationInsights.Web`
2. Update web.config by adding below assembly binding
```xml
   <dependentAssembly>
        <assemblyIdentity name="Microsoft.ApplicationInsights" publicKeyToken="31bf3856ad364e35" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-2.3.0.0" newVersion="2.3.0.0" />
      </dependentAssembly>
    </assemblyBinding>
```